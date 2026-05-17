# General QA Status — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.IndicatorSubmission` (via `erp_qa.v_general_qa_status`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.IndicatorSubmission  →  erp_qa.v_general_qa_status
          │
          └─── all rows ───────────────► dwh.fact_general_qa_status
                                              (joined to dim_aunqa_program
                                               via program_code → program_key)
```

**วัตถุประสงค์:** ดูสถานะการส่งข้อมูลตัวบ่งชี้รายปี (General QA / QA2) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน

**Grain:** `fact_general_qa_status` = 1 row per program × academic_year × assessment_round

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — ไม่มี dimension ใหม่

---

## Source View

### `erp_qa.v_general_qa_status`

| # | Field | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | - | รหัสหลักสูตร/หน่วยงาน | `10101000` |
| 2 | `academic_year` | integer | Y | - | ปีการศึกษา (พ.ศ.) | `2569` |
| 3 | `assessment_round` | integer | Y | - | รอบการประเมิน (เดือน) | `12` |
| 4 | `submission_status` | USER-DEFINED | Y | - | สถานะการส่งข้อมูล | `SUBMITTED` |
| 5 | `is_completed` | boolean | Y | - | `true` = ส่งข้อมูลเสร็จสมบูรณ์แล้ว | `true` |
| 6 | `submissionId` | integer | Y | FK | รหัสอ้างอิงการส่งผลใน IndicatorSubmission | `2` |

**ค่าที่เป็นไปได้ของ `submission_status`:**

| ค่า | ความหมาย |
|---|---|
| `DRAFT` | ร่าง — ยังไม่ส่ง |
| `SUBMITTED` | ส่งข้อมูลแล้ว |

> ชนิด USER-DEFINED ใน PostgreSQL — ETL จะ CAST เป็น TEXT ก่อนนำเข้า DWH

---

## Facts

### `dwh.fact_general_qa_status`

**คำอธิบาย:** สถานะการส่งข้อมูลตัวบ่งชี้ (General QA / QA2) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน  
**Source:** `erp_qa.v_general_qa_status`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × assessment_round

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `general_qa_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `assessment_round` | INTEGER | NOT NULL | - | รอบการประเมิน (เดือน เช่น 6, 9, 12) | `12` |
| `submission_status` | VARCHAR(50) | Y | - | สถานะการส่งข้อมูล (`DRAFT`, `SUBMITTED`) | `SUBMITTED` |
| `is_completed` | BOOLEAN | Y | - | `true` = ส่งข้อมูลเสร็จสมบูรณ์แล้ว | `true` |
| `source_submission_id` | INTEGER | Y | - | รหัสอ้างอิง `submissionId` จาก IndicatorSubmission | `2` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_general_qa_status (
    general_qa_key       SERIAL        PRIMARY KEY,
    program_key          INTEGER       REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year        INTEGER       NOT NULL,
    assessment_round     INTEGER       NOT NULL,
    submission_status    VARCHAR(50),
    is_completed         BOOLEAN,
    source_submission_id INTEGER
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_general_qa_status
    ON dwh.fact_general_qa_status (program_key, academic_year, assessment_round);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ general QA status
python -m etlv2.main --fact fact_general_qa_status

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_general_qa_status --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_general_qa_status

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Filter | หมายเหตุ |
|---|---|---|---|
| `fact_general_qa_status` | DELETE + INSERT | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_general_qa_status`

| general_qa_key | program_key | academic_year | assessment_round | submission_status | is_completed | source_submission_id |
|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | 12 | `SUBMITTED` | true | 2 |
| 2 | 2 | 2569 | 12 | `DRAFT` | false | 3 |
| 3 | 1 | 2569 | 6 | `SUBMITTED` | true | 1 |
| 4 | 3 | 2569 | 12 | NULL | false | NULL |

### ตัวอย่าง Query

```sql
SELECT
    p.program_name,
    p.faculty_name,
    f.academic_year,
    f.assessment_round,
    f.submission_status,
    f.is_completed
FROM dwh.fact_general_qa_status f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
  AND f.assessment_round = 12
ORDER BY p.faculty_name, p.program_name;
```

---

## หมายเหตุ (Notes)

- `submission_status` เป็น USER-DEFINED type ใน PostgreSQL — ETL จะ `CAST` เป็น `TEXT` ก่อนนำเข้า เก็บใน DWH เป็น `VARCHAR(50)`
- แถวที่ `academic_year IS NULL` หรือ `assessment_round IS NULL` จะถูก skip โดย ETL พร้อม log warning
- `assessment_round` มีค่าได้ 3 รอบ คือ **6**, **9** และ **12** เดือน
- `source_submission_id` อ้างอิงกลับไปยัง `erp_qa.IndicatorSubmission.submissionId` สำหรับ drill-through
