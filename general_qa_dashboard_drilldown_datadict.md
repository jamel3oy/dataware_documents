# General QA Dashboard Drilldown — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_general_qa_dashboard_drilldown`  
(รวมข้อมูลสถานะการส่งและแผนปรับปรุงของ QA2)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.v_general_qa_status ────┐
                                ├── erp_qa.v_general_qa_dashboard_drilldown
erp_qa.v_general_qa_ip_status ─┘
          │
          └─── all rows ────────────────► dwh.fact_general_qa_dashboard_drilldown
                                               (joined to dim_aunqa_program
                                                via program_code → program_key)
```

**วัตถุประสงค์:** มุมมอง Drill-down สำหรับ Dashboard General QA (QA2) โดยเฉพาะ รวมสถานะการส่งข้อมูลและสถานะแผนการปรับปรุง (IP) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน

**Grain:** `fact_general_qa_dashboard_drilldown` = 1 row per program × academic_year × assessment_round

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_general_qa_dashboard_drilldown`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร/หน่วยงาน | `10101000` |
| 2 | `program_name` | character varying | Y | ชื่อหลักสูตร | `หลักสูตร...` |
| 3 | `faculty_name` | character varying | Y | ชื่อคณะ | `คณะ...` |
| 4 | `faculty_code` | character varying | Y | รหัสคณะ | `10100000` |
| 5 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2569` |
| 6 | `assessment_round` | integer | Y | รอบการประเมิน (เดือน) | `12` |
| 7 | `submission_status` | USER-DEFINED | Y | สถานะการส่งข้อมูล QA2 | `SUBMITTED` |
| 8 | `is_submission_completed` | boolean | Y | สถานะความเสร็จสมบูรณ์ | `true` |
| 9 | `has_ip_plan` | boolean | Y | มีแผนปรับปรุงหรือไม่ | `true` |
| 10 | `completed_ip_plans` | bigint | Y | จำนวนแผนที่เสร็จแล้ว | `2` |
| 11 | `is_ip_tracked` | boolean | Y | สถานะการติดตามผล | `true` |

---

## Facts

### `dwh.fact_general_qa_dashboard_drilldown`

**คำอธิบาย:** สถานะการส่งข้อมูลและแผนการปรับปรุง (IP) ของ General QA (QA2) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน  
**Source:** `erp_qa.v_general_qa_dashboard_drilldown`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × assessment_round

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `general_qa_drilldown_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `assessment_round` | INTEGER | NOT NULL | - | รอบการประเมิน (6, 9 หรือ 12 เดือน) | `12` |
| `submission_status` | VARCHAR(50) | Y | - | สถานะการส่งข้อมูล QA2 (`DRAFT`, `SUBMITTED`) | `SUBMITTED` |
| `is_submission_completed` | BOOLEAN | Y | - | `true` = ส่งข้อมูลเสร็จสมบูรณ์ | `true` |
| `has_ip_plan` | BOOLEAN | Y | - | `true` = มีแผนการปรับปรุง | `true` |
| `completed_ip_plans` | BIGINT | Y | - | จำนวนแผนที่ดำเนินการเสร็จสิ้นแล้ว | `2` |
| `is_ip_tracked` | BOOLEAN | Y | - | `true` = มีการติดตามผลแผน IP แล้ว | `true` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_general_qa_dashboard_drilldown (
    general_qa_drilldown_key  SERIAL       PRIMARY KEY,
    program_key               INTEGER      REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year             INTEGER      NOT NULL,
    assessment_round          INTEGER      NOT NULL,
    submission_status         VARCHAR(50),
    is_submission_completed   BOOLEAN,
    has_ip_plan               BOOLEAN,
    completed_ip_plans        BIGINT,
    is_ip_tracked             BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_general_qa_dashboard_drilldown
    ON dwh.fact_general_qa_dashboard_drilldown (program_key, academic_year, assessment_round);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ General QA dashboard drilldown
python -m etlv2.main --fact fact_general_qa_dashboard_drilldown

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_general_qa_dashboard_drilldown --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_general_qa_dashboard_drilldown

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Dedup | Filter | หมายเหตุ |
|---|---|---|---|---|
| `fact_general_qa_dashboard_drilldown` | DELETE + INSERT | `DISTINCT ON (program_code, academic_year, assessment_round)` | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program                        (program_name, faculty_name, faculty_code)

dwh.fact_general_qa_status                   (grain: program × year × round  — QA2 submission เท่านั้น)
dwh.fact_general_qa_ip_status                (grain: program × year  — QA2 IP summary)
dwh.fact_general_qa_dashboard_drilldown      (grain: program × year × round) ← ตัวนี้ (QA2 รวม)
dwh.fact_dashboard_drilldown                 (grain: program × year  — AUN-QA dashboard สรุป)
dwh.fact_qa_overall_combined_full            (grain: program × year × round  — รวมทุกระบบ)
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_general_qa_dashboard_drilldown`

| general_qa_drilldown_key | program_key | academic_year | assessment_round | submission_status | is_submission_completed | has_ip_plan | completed_ip_plans | is_ip_tracked |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | 12 | `SUBMITTED` | true | true | 3 | true |
| 2 | 2 | 2569 | 12 | `SUBMITTED` | true | false | 0 | false |
| 3 | 3 | 2569 | 12 | `DRAFT` | false | true | 1 | false |
| 4 | 1 | 2569 | 6 | `SUBMITTED` | true | true | 2 | true |

### ตัวอย่าง Query Drill-down รายคณะ

```sql
SELECT
    p.faculty_name,
    p.program_name,
    f.academic_year,
    f.assessment_round,
    f.submission_status,
    f.is_submission_completed,
    f.has_ip_plan,
    f.completed_ip_plans,
    f.is_ip_tracked
FROM dwh.fact_general_qa_dashboard_drilldown f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year    = 2569
  AND f.assessment_round = 12
ORDER BY p.faculty_name, p.program_name;
```

### ตัวอย่าง Query สรุปสถิติรายคณะ

```sql
SELECT
    p.faculty_name,
    f.academic_year,
    f.assessment_round,
    COUNT(*)                                                    AS total_programs,
    COUNT(*) FILTER (WHERE f.is_submission_completed)           AS qa2_completed,
    COUNT(*) FILTER (WHERE f.has_ip_plan)                       AS has_ip_plan,
    SUM(f.completed_ip_plans)                                   AS total_completed_ip,
    COUNT(*) FILTER (WHERE f.is_ip_tracked)                     AS ip_tracked
FROM dwh.fact_general_qa_dashboard_drilldown f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
GROUP BY p.faculty_name, f.academic_year, f.assessment_round
ORDER BY p.faculty_name, f.assessment_round;
```

---

## หมายเหตุ (Notes)

- `submission_status` เป็น USER-DEFINED type ใน PostgreSQL — ETL จะ `CAST` เป็น `TEXT` ก่อนนำเข้า เก็บใน DWH เป็น `VARCHAR(50)`
- ETL ใช้ `DISTINCT ON (program_code, academic_year, assessment_round)` เพื่อป้องกัน duplicate ที่อาจเกิดจากการ JOIN ของ view ต้นทาง
- แถวที่ `academic_year IS NULL`, `assessment_round IS NULL` หรือ `program_code IS NULL` จะถูก skip พร้อม log warning
- `program_name`, `faculty_name`, `faculty_code` ไม่เก็บซ้ำในตาราง fact — ใช้ JOIN กับ `dim_aunqa_program` แทน
- ต่างจาก `fact_dashboard_drilldown` (AUN-QA, grain: program × year) ตรงที่ตารางนี้เป็น **General QA (QA2)** และ grain ละเอียดกว่าคือ per program × year × **round**
