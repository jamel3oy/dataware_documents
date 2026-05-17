# AUNQA Data Warehouse — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.aunqadepartment` + `erp_qa.assessment_forms` (via `erp_qa.v_aunqa_assessment_status`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.aunqadepartment
  LEFT JOIN erp_qa.assessment_forms
  → erp_qa.v_aunqa_assessment_status   (source view)

erp_qa.v_aunqa_assessment_status  →  dwh.dim_aunqa_program
                                  →  dwh.fact_aunqa_assessment_status
```

**Grain:** `fact_aunqa_assessment_status` = 1 row per program × academic_year × assessment_round

---

## Source View

### `erp_qa.v_aunqa_assessment_status`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร/หน่วยงาน (อ้างอิงจาก dep_id) | `10101000` |
| 2 | `program_name` | character varying | Y | ชื่อหลักสูตร | `หลักสูตร...` |
| 3 | `faculty_name` | character varying | Y | ชื่อคณะที่สังกัด | `คณะ...` |
| 4 | `faculty_code` | character varying | Y | รหัสคณะ | `10100000` |
| 5 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2566` |
| 6 | `assessment_round` | integer | Y | รอบการประเมิน (เดือน) | `12` |
| 7 | `is_self_completed` | boolean | Y | `true` = ส่งเล่มประเมินตนเองแล้ว | `true` |
| 8 | `is_evaluator_completed` | boolean | Y | `true` = กรรมการตรวจเสร็จแล้ว | `false` |
| 9 | `form_id` | integer | Y | รหัสอ้างอิงแบบฟอร์มประเมินในระบบ | `66` |

---

## Dimensions

### `dwh.dim_aunqa_program`

**คำอธิบาย:** ข้อมูลหลักสูตร/หน่วยงานที่ขอรับการประเมิน AUN-QA  
**Source:** `erp_qa.v_aunqa_assessment_status` (DISTINCT program_code)  
**Strategy:** UPSERT ON CONFLICT (program_code) DO UPDATE  
**Grain:** 1 row per unique program_code

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `program_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_code` | VARCHAR(20) | NOT NULL | NK | รหัสหลักสูตร (จาก dep_id ใน aunqadepartment) | `10101000` |
| `program_name` | VARCHAR(500) | Y | - | ชื่อหลักสูตร | `หลักสูตรวิทยาศาสตรบัณฑิต...` |
| `faculty_code` | VARCHAR(20) | Y | - | รหัสคณะที่หลักสูตรสังกัด | `10100000` |
| `faculty_name` | VARCHAR(500) | Y | - | ชื่อคณะที่หลักสูตรสังกัด | `คณะวิทยาศาสตร์` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.dim_aunqa_program (
    program_key   SERIAL        PRIMARY KEY,
    program_code  VARCHAR(20)   NOT NULL UNIQUE,
    program_name  VARCHAR(500),
    faculty_code  VARCHAR(20),
    faculty_name  VARCHAR(500)
);
```

---

## Facts

### `dwh.fact_aunqa_assessment_status`

**คำอธิบาย:** สถานะการส่งแบบประเมินตนเอง (Self-Assessment) และสถานะการตรวจของกรรมการ (Evaluator) แยกตามรายหลักสูตร ปีการศึกษา และรอบการประเมิน  
**Source:** `erp_qa.v_aunqa_assessment_status`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × assessment_round

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `assessment_status_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ. เช่น 2566) | `2566` |
| `assessment_round` | INTEGER | NOT NULL | - | รอบการประเมิน (6, 9 หรือ 12 เดือน) | `12` |
| `is_self_completed` | BOOLEAN | Y | - | `true` = ส่งเล่มประเมินตนเองแล้ว, `false` = ยังไม่ส่ง | `true` |
| `is_evaluator_completed` | BOOLEAN | Y | - | `true` = กรรมการตรวจเสร็จแล้ว, `false` = ยังตรวจไม่เสร็จ | `false` |
| `source_form_id` | INTEGER | Y | - | รหัสอ้างอิงแบบฟอร์มประเมินใน erp_qa.assessment_forms | `66` |

**Unique Index:**
```sql
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_aunqa_status
    ON dwh.fact_aunqa_assessment_status (program_key, academic_year, assessment_round);
```

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_aunqa_assessment_status (
    assessment_status_key  SERIAL   PRIMARY KEY,
    program_key            INTEGER  REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year          INTEGER  NOT NULL,
    assessment_round       INTEGER  NOT NULL,
    is_self_completed      BOOLEAN,
    is_evaluator_completed BOOLEAN,
    source_form_id         INTEGER
);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# โหลดเฉพาะ aunqa (dimension ก่อน แล้วตาม fact)
python -m etlv2.main --dim dim_aunqa_program --fact fact_aunqa_assessment_status

# โหลดเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --dim dim_aunqa_program --fact fact_aunqa_assessment_status --year 2567

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Data Flow

```
erp_qa.aunqadepartment ──┐
                          ├── erp_qa.v_aunqa_assessment_status
erp_qa.assessment_forms ──┘
          │
          ├─── DISTINCT program_code ──► dwh.dim_aunqa_program
          │
          └─── all rows ───────────────► dwh.fact_aunqa_assessment_status
                                              (joined to dim_aunqa_program
                                               via program_code → program_key)
```

### Load Strategy

| Table | Strategy | Filter | Trigger |
|---|---|---|---|
| `dim_aunqa_program` | UPSERT (ON CONFLICT UPDATE) | ไม่มี (full) | ทุกครั้ง |
| `fact_aunqa_assessment_status` | DELETE + INSERT | `academic_year` (ถ้าระบุ) หรือ full reload | ทุกครั้ง |

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.dim_aunqa_program`

| program_key | program_code | program_name | faculty_code | faculty_name |
|---|---|---|---|---|
| 1 | `10101000` | หลักสูตรวิทยาศาสตรบัณฑิต สาขาวิทยาการคอมพิวเตอร์ | `10100000` | คณะวิทยาศาสตร์ |
| 2 | `10102000` | หลักสูตรวิทยาศาสตรบัณฑิต สาขาคณิตศาสตร์ | `10100000` | คณะวิทยาศาสตร์ |

### `dwh.fact_aunqa_assessment_status`

| assessment_status_key | program_key | academic_year | assessment_round | is_self_completed | is_evaluator_completed | source_form_id |
|---|---|---|---|---|---|---|
| 1 | 1 | 2566 | 12 | true | false | 66 |
| 2 | 2 | 2566 | 12 | true | true | 67 |
| 3 | 1 | 2567 | 6 | false | false | NULL |

---

## หมายเหตุ (Notes)

- `assessment_round` มีค่าได้ 3 รอบ คือ **6**, **9** และ **12** เดือน
- ถ้า `form_id` เป็น NULL หมายความว่ายังไม่มีการสร้างแบบฟอร์มในระบบ (หลักสูตรอยู่ใน aunqadepartment แต่ยังไม่มี assessment_forms)
- `is_self_completed = false` และ `is_evaluator_completed = false` พร้อมกัน = ยังไม่เริ่มกระบวนการประเมิน
- Unique constraint บน `(program_key, academic_year, assessment_round)` ป้องกัน duplicate grain
