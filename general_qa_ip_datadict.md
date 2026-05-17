# General QA IP Status — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_general_qa_ip_status`  
(สร้างจาก `erp_qa.IndicatorImprovementPlan`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.IndicatorImprovementPlan
          │
          └── erp_qa.v_general_qa_ip_status ──► dwh.fact_general_qa_ip_status
                                                     (joined to dim_aunqa_program
                                                      via program_code → program_key)
```

**วัตถุประสงค์:** สรุปสถานะแผนการปรับปรุง (Improvement Plan) ของระบบ General QA (QA2) แยกตามรายหลักสูตรและปีการศึกษา

**Grain:** `fact_general_qa_ip_status` = 1 row per program × academic_year

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_general_qa_ip_status`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร/หน่วยงาน | `10101000` |
| 2 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2569` |
| 3 | `total_plans` | bigint | Y | จำนวนแผนการปรับปรุงทั้งหมด | `5` |
| 4 | `completed_plans` | bigint | Y | จำนวนแผนที่ดำเนินการเสร็จสิ้นแล้ว | `3` |
| 5 | `is_tracked` | boolean | Y | สถานะว่ามีการติดตามผลแล้วหรือไม่ | `true` |

---

## Facts

### `dwh.fact_general_qa_ip_status`

**คำอธิบาย:** สรุปสถานะแผนการปรับปรุง (IP) ของ General QA แยกตามรายหลักสูตรและปีการศึกษา  
**Source:** `erp_qa.v_general_qa_ip_status`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `general_qa_ip_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `total_plans` | BIGINT | Y | - | จำนวนแผนการปรับปรุงทั้งหมด | `5` |
| `completed_plans` | BIGINT | Y | - | จำนวนแผนที่ดำเนินการเสร็จสิ้นแล้ว | `3` |
| `is_tracked` | BOOLEAN | Y | - | `true` = มีการติดตามผลแล้ว | `true` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_general_qa_ip_status (
    general_qa_ip_key  SERIAL   PRIMARY KEY,
    program_key        INTEGER  REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year      INTEGER  NOT NULL,
    total_plans        BIGINT,
    completed_plans    BIGINT,
    is_tracked         BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_general_qa_ip_status
    ON dwh.fact_general_qa_ip_status (program_key, academic_year);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ General QA IP status
python -m etlv2.main --fact fact_general_qa_ip_status

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_general_qa_ip_status --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_general_qa_ip_status

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Dedup | Filter | หมายเหตุ |
|---|---|---|---|---|
| `fact_general_qa_ip_status` | DELETE + INSERT | `DISTINCT ON (program_code, academic_year)` | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program                (program_name, faculty_name, faculty_code)

dwh.fact_general_qa_status           (grain: program × year × round  — QA2 submission status)
dwh.fact_general_qa_ip_status        (grain: program × year) ← ตัวนี้ (IP plan summary)
dwh.fact_ip_tracking_status          (grain: program × year × report_id — AUN-QA IP tracking)
dwh.fact_aunqa_assessment_status     (grain: program × year × round  — AUN-QA)
dwh.fact_qa_overall_status           (grain: program × year × round  — รวมทั้งสองระบบ)
dwh.fact_dashboard_drilldown         (grain: program × year — สรุป dashboard)
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_general_qa_ip_status`

| general_qa_ip_key | program_key | academic_year | total_plans | completed_plans | is_tracked |
|---|---|---|---|---|---|
| 1 | 1 | 2569 | 5 | 3 | true |
| 2 | 2 | 2569 | 4 | 4 | true |
| 3 | 3 | 2569 | 6 | 1 | false |
| 4 | 1 | 2568 | 3 | 3 | true |

### ตัวอย่าง Query สถิติแผนการปรับปรุงรายคณะ

```sql
SELECT
    p.faculty_name,
    f.academic_year,
    SUM(f.total_plans)     AS total_plans,
    SUM(f.completed_plans) AS completed_plans,
    ROUND(
        100.0 * SUM(f.completed_plans) / NULLIF(SUM(f.total_plans), 0), 1
    )                      AS completion_pct,
    COUNT(*) FILTER (WHERE f.is_tracked) AS programs_tracked
FROM dwh.fact_general_qa_ip_status f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
GROUP BY p.faculty_name, f.academic_year
ORDER BY p.faculty_name;
```

---

## หมายเหตุ (Notes)

- ETL ใช้ `DISTINCT ON (program_code, academic_year)` เพื่อป้องกัน duplicate ที่อาจเกิดขึ้นจาก view ต้นทาง
- แถวที่ `academic_year IS NULL` หรือ `program_code IS NULL` จะถูก skip พร้อม log warning
- `program_name`, `faculty_name`, `faculty_code` ไม่เก็บซ้ำในตาราง fact — ใช้ JOIN กับ `dim_aunqa_program` แทน
- ต่างจาก `fact_ip_tracking_status` (AUN-QA IP) ตรงที่ตารางนี้เป็นข้อมูล IP ของระบบ **General QA (QA2)** และ grain คือ per program × year (ไม่มี report_id)
