# QA Overall Status Combined — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_qa_overall_status_combined`  
(รวมจาก `erp_qa.v_aunqa_assessment_status` + `erp_qa.v_general_qa_status`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.v_aunqa_assessment_status ──┐
                                    ├── erp_qa.v_qa_overall_status_combined
erp_qa.v_general_qa_status ────────┘
          │
          └─── all rows ───────────────► dwh.fact_qa_overall_status
                                              (joined to dim_aunqa_program
                                               via program_code → program_key)
```

**วัตถุประสงค์:** มุมมองรวมสถานะความคืบหน้าของทั้งระบบ AUN-QA และ General QA (QA2) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน

**Grain:** `fact_qa_overall_status` = 1 row per program × academic_year × assessment_round

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_qa_overall_status_combined`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร/หน่วยงาน | `10101000` |
| 2 | `program_name` | character varying | Y | ชื่อหลักสูตร | `หลักสูตร...` |
| 3 | `faculty_name` | character varying | Y | ชื่อคณะ | `คณะ...` |
| 4 | `faculty_code` | character varying | Y | รหัสคณะ | `10100000` |
| 5 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2569` |
| 6 | `assessment_round` | integer | Y | รอบการประเมิน (เดือน) | `12` |
| 7 | `is_aunqa_self_completed` | boolean | Y | สถานะการส่งเล่ม SAR (AUN-QA) | `true` |
| 8 | `is_aunqa_evaluator_completed` | boolean | Y | สถานะการตรวจโดยกรรมการ (AUN-QA) | `false` |
| 9 | `general_qa_status` | USER-DEFINED | Y | สถานะการส่งข้อมูล QA2 | `SUBMITTED` |
| 10 | `is_general_qa_completed` | boolean | Y | สถานะความเสร็จสมบูรณ์ของ QA2 | `true` |

---

## Facts

### `dwh.fact_qa_overall_status`

**คำอธิบาย:** สถานะรวมของ AUN-QA และ General QA (QA2) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน  
**Source:** `erp_qa.v_qa_overall_status_combined`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × assessment_round

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `qa_overall_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `assessment_round` | INTEGER | NOT NULL | - | รอบการประเมิน (6, 9 หรือ 12 เดือน) | `12` |
| `is_aunqa_self_completed` | BOOLEAN | Y | - | `true` = ส่งเล่ม SAR แล้ว | `true` |
| `is_aunqa_evaluator_completed` | BOOLEAN | Y | - | `true` = กรรมการตรวจเสร็จแล้ว | `false` |
| `general_qa_status` | VARCHAR(50) | Y | - | สถานะการส่งข้อมูล QA2 (`DRAFT`, `SUBMITTED`) | `SUBMITTED` |
| `is_general_qa_completed` | BOOLEAN | Y | - | `true` = ส่งข้อมูล QA2 เสร็จสมบูรณ์ | `true` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_qa_overall_status (
    qa_overall_key               SERIAL       PRIMARY KEY,
    program_key                  INTEGER      REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year                INTEGER      NOT NULL,
    assessment_round             INTEGER      NOT NULL,
    is_aunqa_self_completed      BOOLEAN,
    is_aunqa_evaluator_completed BOOLEAN,
    general_qa_status            VARCHAR(50),
    is_general_qa_completed      BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_qa_overall_status
    ON dwh.fact_qa_overall_status (program_key, academic_year, assessment_round);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ QA overall status
python -m etlv2.main --fact fact_qa_overall_status

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_qa_overall_status --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_qa_overall_status

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Dedup | Filter | หมายเหตุ |
|---|---|---|---|---|
| `fact_qa_overall_status` | DELETE + INSERT | `DISTINCT ON (program_code, academic_year, assessment_round)` | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program                (program_name, faculty_name, faculty_code)

dwh.fact_aunqa_assessment_status     (grain: program × year × round  — AUN-QA เท่านั้น)
dwh.fact_general_qa_status           (grain: program × year × round  — QA2 เท่านั้น)
dwh.fact_qa_overall_status           (grain: program × year × round) ← ตัวนี้ (รวมทั้งสองระบบ)
dwh.fact_ip_tracking_status          (grain: program × year × report_id)
dwh.fact_dashboard_drilldown         (grain: program × year — สรุป)
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_qa_overall_status`

| qa_overall_key | program_key | academic_year | assessment_round | is_aunqa_self_completed | is_aunqa_evaluator_completed | general_qa_status | is_general_qa_completed |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | 12 | true | false | `SUBMITTED` | true |
| 2 | 2 | 2569 | 12 | true | true | `SUBMITTED` | true |
| 3 | 3 | 2569 | 12 | false | false | `DRAFT` | false |
| 4 | 1 | 2569 | 6 | true | false | `SUBMITTED` | true |

### ตัวอย่าง Query สำหรับ Dashboard รวม

```sql
SELECT
    p.faculty_name,
    p.program_name,
    f.academic_year,
    f.assessment_round,
    f.is_aunqa_self_completed,
    f.is_aunqa_evaluator_completed,
    f.general_qa_status,
    f.is_general_qa_completed
FROM dwh.fact_qa_overall_status f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
  AND f.assessment_round = 12
ORDER BY p.faculty_name, p.program_name;
```

---

## หมายเหตุ (Notes)

- `general_qa_status` เป็น USER-DEFINED type ใน PostgreSQL — ETL จะ `CAST` เป็น `TEXT` ก่อนนำเข้า เก็บใน DWH เป็น `VARCHAR(50)`
- ETL ใช้ `DISTINCT ON (program_code, academic_year, assessment_round)` เพื่อป้องกัน duplicate ที่อาจเกิดจากการ JOIN ของ view ต้นทาง
- แถวที่ `academic_year IS NULL` หรือ `assessment_round IS NULL` จะถูก skip พร้อม log warning
- `program_name`, `faculty_name`, `faculty_code` ไม่เก็บซ้ำในตาราง fact — ใช้ JOIN กับ `dim_aunqa_program` แทน
- ตารางนี้เหมาะสำหรับ Dashboard ที่ต้องการเปรียบเทียบสถานะ AUN-QA กับ QA2 ในมุมมองเดียวกัน
