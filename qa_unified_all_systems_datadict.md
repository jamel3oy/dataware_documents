# QA Unified All Systems — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_qa_unified_all_systems`  
(Long-format view รวม AUN-QA และ General QA เพื่อการเปรียบเทียบ)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.v_aunqa_assessment_status ──┐
                                    ├── erp_qa.v_qa_unified_all_systems  (Long Format)
erp_qa.v_general_qa_status ────────┘
          │
          └─── all rows ────────────────► dwh.fact_qa_unified_all_systems
                                               (joined to dim_aunqa_program
                                                via program_code → program_key)
```

**วัตถุประสงค์:** มุมมองมาตรฐานที่รวมทั้งระบบ AUN-QA และ General QA เข้าด้วยกันในรูปแบบ **Long Format** เหมาะสำหรับการทำกราฟเปรียบเทียบระหว่าง 2 ระบบ

**Grain:** `fact_qa_unified_all_systems` = **2 rows per program × academic_year**  
(1 row สำหรับ `AUN-QA`, 1 row สำหรับ `General QA` — แยกด้วย `qa_system_type`)

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_qa_unified_all_systems`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร/หน่วยงาน | `10101000` |
| 2 | `program_name` | character varying | Y | ชื่อหลักสูตร | `หลักสูตร...` |
| 3 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2569` |
| 4 | `qa_system_type` | text | Y | ประเภทระบบ QA | `AUN-QA` หรือ `General QA` |
| 5 | `unified_status` | text | Y | สถานะที่ปรับมาตรฐานแล้ว | `SUBMITTED` |
| 6 | `is_completed` | boolean | Y | สถานะเสร็จสมบูรณ์ | `true` |
| 7 | `has_ip_plan` | boolean | Y | มีแผนปรับปรุงหรือไม่ | `true` |

---

## Facts

### `dwh.fact_qa_unified_all_systems`

**คำอธิบาย:** สถานะ QA แบบ Long Format รวม AUN-QA และ General QA แยกตามรายหลักสูตรและปีการศึกษา  
**Source:** `erp_qa.v_qa_unified_all_systems`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 2 rows per program × academic_year (แยกด้วย `qa_system_type`)

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `qa_unified_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `qa_system_type` | VARCHAR(50) | NOT NULL | - | ประเภทระบบ: `AUN-QA` หรือ `General QA` | `AUN-QA` |
| `unified_status` | VARCHAR(100) | Y | - | สถานะที่ปรับมาตรฐานแล้ว | `SUBMITTED` |
| `is_completed` | BOOLEAN | Y | - | `true` = เสร็จสมบูรณ์ | `true` |
| `has_ip_plan` | BOOLEAN | Y | - | `true` = มีแผนการปรับปรุง | `true` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_qa_unified_all_systems (
    qa_unified_key  SERIAL       PRIMARY KEY,
    program_key     INTEGER      REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year   INTEGER      NOT NULL,
    qa_system_type  VARCHAR(50)  NOT NULL,
    unified_status  VARCHAR(100),
    is_completed    BOOLEAN,
    has_ip_plan     BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_qa_unified_all_systems
    ON dwh.fact_qa_unified_all_systems (program_key, academic_year, qa_system_type);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ QA unified all systems
python -m etlv2.main --fact fact_qa_unified_all_systems

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_qa_unified_all_systems --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_qa_unified_all_systems

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Dedup | Filter | หมายเหตุ |
|---|---|---|---|---|
| `fact_qa_unified_all_systems` | DELETE + INSERT | `DISTINCT ON (program_code, academic_year, qa_system_type)` | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program              (program_name, faculty_name, faculty_code)

dwh.fact_qa_unified_all_systems    (grain: program × year × qa_system_type) ← ตัวนี้ (Long Format)
dwh.fact_qa_overall_combined_full  (grain: program × year × round  — Wide Format รวมทุกระบบ)
dwh.fact_dashboard_drilldown       (grain: program × year  — AUN-QA dashboard สรุป)
dwh.fact_general_qa_dashboard_drilldown (grain: program × year × round — QA2 dashboard)
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_qa_unified_all_systems`

| qa_unified_key | program_key | academic_year | qa_system_type | unified_status | is_completed | has_ip_plan |
|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | `AUN-QA` | `SUBMITTED` | true | true |
| 2 | 1 | 2569 | `General QA` | `SUBMITTED` | true | true |
| 3 | 2 | 2569 | `AUN-QA` | `SUBMITTED` | true | false |
| 4 | 2 | 2569 | `General QA` | `DRAFT` | false | false |

> แต่ละ `program_key × academic_year` จะมี 2 แถว — หนึ่งสำหรับ `AUN-QA` และหนึ่งสำหรับ `General QA`

### ตัวอย่าง Query เปรียบเทียบ 2 ระบบ รายคณะ

```sql
SELECT
    p.faculty_name,
    f.academic_year,
    f.qa_system_type,
    COUNT(*)                                   AS total_programs,
    COUNT(*) FILTER (WHERE f.is_completed)     AS completed,
    COUNT(*) FILTER (WHERE f.has_ip_plan)      AS has_ip_plan,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE f.is_completed) / COUNT(*), 1
    )                                          AS completion_pct
FROM dwh.fact_qa_unified_all_systems f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
GROUP BY p.faculty_name, f.academic_year, f.qa_system_type
ORDER BY p.faculty_name, f.qa_system_type;
```

### ตัวอย่าง Query Pivot เปรียบเทียบ AUN-QA vs General QA รายหลักสูตร

```sql
SELECT
    p.program_name,
    p.faculty_name,
    f.academic_year,
    MAX(f.is_completed) FILTER (WHERE f.qa_system_type = 'AUN-QA')     AS aunqa_completed,
    MAX(f.is_completed) FILTER (WHERE f.qa_system_type = 'General QA') AS general_qa_completed,
    MAX(f.has_ip_plan)  FILTER (WHERE f.qa_system_type = 'AUN-QA')     AS aunqa_has_ip,
    MAX(f.has_ip_plan)  FILTER (WHERE f.qa_system_type = 'General QA') AS general_qa_has_ip
FROM dwh.fact_qa_unified_all_systems f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
GROUP BY p.program_name, p.faculty_name, f.academic_year
ORDER BY p.faculty_name, p.program_name;
```

---

## หมายเหตุ (Notes)

- ตารางนี้ใช้รูปแบบ **Long Format** — แต่ละหลักสูตร×ปีจะมี 2 แถว แยกตาม `qa_system_type` (`AUN-QA` / `General QA`) เหมาะสำหรับ charting library ที่รับข้อมูลแบบ stacked/grouped
- `qa_system_type` และ `unified_status` เป็น `text` ใน PostgreSQL — ไม่ต้อง CAST เพิ่มเติม
- ETL ใช้ `DISTINCT ON (program_code, academic_year, qa_system_type)` เพื่อป้องกัน duplicate
- แถวที่ `academic_year IS NULL`, `program_code IS NULL` หรือ `qa_system_type IS NULL` จะถูก skip พร้อม log warning
- หากต้องการรูปแบบ Wide Format (ทุกคอลัมน์ในแถวเดียว) ให้ใช้ `fact_qa_overall_combined_full` แทน
