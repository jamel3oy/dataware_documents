# QA Overall Status Combined Full — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_qa_overall_status_combined_full`  
(รวมข้อมูลจาก View สถานะและ IP ทั้งหมด — AUN-QA + General QA)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.v_aunqa_assessment_status ──┐
erp_qa.v_ip_tracking_status ───────┤
erp_qa.v_general_qa_status ────────┼── erp_qa.v_qa_overall_status_combined_full
erp_qa.v_general_qa_ip_status ─────┘
          │
          └─── all rows ────────────────► dwh.fact_qa_overall_combined_full
                                               (joined to dim_aunqa_program
                                                via program_code → program_key)
```

**วัตถุประสงค์:** มุมมองรวมสถานะความคืบหน้าและแผนปรับปรุง (IP) ทั้งระบบ AUN-QA และ General QA (QA2) ในตารางเดียว แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน

**Grain:** `fact_qa_overall_combined_full` = 1 row per program × academic_year × assessment_round

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_qa_overall_status_combined_full`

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
| 9 | `has_aunqa_ip_plan` | boolean | Y | มีแผนปรับปรุง AUN-QA หรือไม่ | `true` |
| 10 | `general_qa_status` | USER-DEFINED | Y | สถานะการส่งข้อมูล QA2 | `SUBMITTED` |
| 11 | `is_general_qa_completed` | boolean | Y | สถานะความเสร็จสมบูรณ์ของ QA2 | `true` |
| 12 | `has_general_qa_ip_plan` | boolean | Y | มีแผนปรับปรุง General QA หรือไม่ | `true` |

---

## Facts

### `dwh.fact_qa_overall_combined_full`

**คำอธิบาย:** สถานะรวมสมบูรณ์ของ AUN-QA และ General QA (QA2) พร้อมสถานะแผนการปรับปรุง (IP) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน  
**Source:** `erp_qa.v_qa_overall_status_combined_full`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × assessment_round

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `qa_full_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `assessment_round` | INTEGER | NOT NULL | - | รอบการประเมิน (6, 9 หรือ 12 เดือน) | `12` |
| `is_aunqa_self_completed` | BOOLEAN | Y | - | `true` = ส่งเล่ม SAR แล้ว | `true` |
| `is_aunqa_evaluator_completed` | BOOLEAN | Y | - | `true` = กรรมการตรวจเสร็จแล้ว | `false` |
| `has_aunqa_ip_plan` | BOOLEAN | Y | - | `true` = มีแผนปรับปรุง AUN-QA | `true` |
| `general_qa_status` | VARCHAR(50) | Y | - | สถานะการส่งข้อมูล QA2 (`DRAFT`, `SUBMITTED`) | `SUBMITTED` |
| `is_general_qa_completed` | BOOLEAN | Y | - | `true` = ส่งข้อมูล QA2 เสร็จสมบูรณ์ | `true` |
| `has_general_qa_ip_plan` | BOOLEAN | Y | - | `true` = มีแผนปรับปรุง General QA | `true` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_qa_overall_combined_full (
    qa_full_key                  SERIAL       PRIMARY KEY,
    program_key                  INTEGER      REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year                INTEGER      NOT NULL,
    assessment_round             INTEGER      NOT NULL,
    is_aunqa_self_completed      BOOLEAN,
    is_aunqa_evaluator_completed BOOLEAN,
    has_aunqa_ip_plan            BOOLEAN,
    general_qa_status            VARCHAR(50),
    is_general_qa_completed      BOOLEAN,
    has_general_qa_ip_plan       BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_qa_overall_combined_full
    ON dwh.fact_qa_overall_combined_full (program_key, academic_year, assessment_round);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ QA overall combined full
python -m etlv2.main --fact fact_qa_overall_combined_full

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_qa_overall_combined_full --year 2569

# รันพร้อม dim (ถ้ายังไม่มี dim_aunqa_program)
python -m etlv2.main --dim dim_aunqa_program --fact fact_qa_overall_combined_full

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Dedup | Filter | หมายเหตุ |
|---|---|---|---|---|
| `fact_qa_overall_combined_full` | DELETE + INSERT | `DISTINCT ON (program_code, academic_year, assessment_round)` | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program                  (program_name, faculty_name, faculty_code)

dwh.fact_aunqa_assessment_status       (grain: program × year × round  — AUN-QA status เท่านั้น)
dwh.fact_ip_tracking_status            (grain: program × year × report_id — AUN-QA IP tracking)
dwh.fact_general_qa_status             (grain: program × year × round  — QA2 status เท่านั้น)
dwh.fact_general_qa_ip_status          (grain: program × year  — QA2 IP summary)
dwh.fact_qa_overall_status             (grain: program × year × round  — รวม AUN-QA + QA2 status)
dwh.fact_qa_overall_combined_full      (grain: program × year × round) ← ตัวนี้ (รวมทุกอย่าง)
dwh.fact_dashboard_drilldown           (grain: program × year — สรุป dashboard)
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_qa_overall_combined_full`

| qa_full_key | program_key | academic_year | assessment_round | is_aunqa_self_completed | is_aunqa_evaluator_completed | has_aunqa_ip_plan | general_qa_status | is_general_qa_completed | has_general_qa_ip_plan |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | 12 | true | false | true | `SUBMITTED` | true | true |
| 2 | 2 | 2569 | 12 | true | true | false | `SUBMITTED` | true | true |
| 3 | 3 | 2569 | 12 | false | false | false | `DRAFT` | false | false |
| 4 | 1 | 2569 | 6 | true | false | true | `SUBMITTED` | true | false |

### ตัวอย่าง Query Dashboard สรุปรายคณะ

```sql
SELECT
    p.faculty_name,
    f.academic_year,
    f.assessment_round,
    COUNT(*)                                                  AS total_programs,
    COUNT(*) FILTER (WHERE f.is_aunqa_self_completed)         AS aunqa_sar_submitted,
    COUNT(*) FILTER (WHERE f.is_aunqa_evaluator_completed)    AS aunqa_evaluated,
    COUNT(*) FILTER (WHERE f.has_aunqa_ip_plan)               AS aunqa_has_ip,
    COUNT(*) FILTER (WHERE f.is_general_qa_completed)         AS general_qa_completed,
    COUNT(*) FILTER (WHERE f.has_general_qa_ip_plan)          AS general_qa_has_ip
FROM dwh.fact_qa_overall_combined_full f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year    = 2569
  AND f.assessment_round = 12
GROUP BY p.faculty_name, f.academic_year, f.assessment_round
ORDER BY p.faculty_name;
```

---

## หมายเหตุ (Notes)

- `general_qa_status` เป็น USER-DEFINED type ใน PostgreSQL — ETL จะ `CAST` เป็น `TEXT` ก่อนนำเข้า เก็บใน DWH เป็น `VARCHAR(50)`
- ETL ใช้ `DISTINCT ON (program_code, academic_year, assessment_round)` เพื่อป้องกัน duplicate ที่อาจเกิดจากการ JOIN ของ view ต้นทาง
- แถวที่ `academic_year IS NULL`, `assessment_round IS NULL` หรือ `program_code IS NULL` จะถูก skip พร้อม log warning
- `program_name`, `faculty_name`, `faculty_code` ไม่เก็บซ้ำในตาราง fact — ใช้ JOIN กับ `dim_aunqa_program` แทน
- ตารางนี้เป็น **ตารางรวมสมบูรณ์ที่สุด** สำหรับ QA Dashboard ที่ต้องการข้อมูลครบทั้ง AUN-QA, AUN-QA IP, General QA และ General QA IP ในมุมมองเดียวกัน
