# Dashboard Drilldown Combined — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.v_dashboard_drilldown_combined`  
(รวมจาก `erp_qa.v_aunqa_assessment_status` + `erp_qa.v_ip_tracking_status`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.v_aunqa_assessment_status ──┐
                                    ├── erp_qa.v_dashboard_drilldown_combined
erp_qa.v_ip_tracking_status ───────┘
          │
          └─── all rows ───────────────► dwh.fact_dashboard_drilldown
                                              (joined to dim_aunqa_program
                                               via program_code → program_key)
```

**วัตถุประสงค์:** รวมข้อมูลสถานะ AUN-QA และแผนปรับปรุง (IP) ไว้ใน Dataset เดียว เพื่อสร้าง Dashboard ครบวงจร (แนะนำให้ใช้ตัวนี้เป็นหลัก)

**Grain:** `fact_dashboard_drilldown` = 1 row per program × academic_year

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` — เก็บ `program_name`, `faculty_name`, `faculty_code` ไว้แล้ว ไม่ซ้ำในตาราง fact

---

## Source View

### `erp_qa.v_dashboard_drilldown_combined`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร | `10101000` |
| 2 | `program_name` | character varying | Y | ชื่อหลักสูตร | `หลักสูตร...` |
| 3 | `faculty_name` | character varying | Y | ชื่อคณะ | `คณะ...` |
| 4 | `academic_year` | integer | Y | ปีการศึกษา (พ.ศ.) | `2569` |
| 5 | `is_self_completed` | boolean | Y | สถานะการส่งเล่ม SAR | `true` |
| 6 | `is_evaluator_completed` | boolean | Y | สถานะการตรวจโดยกรรมการ | `false` |
| 7 | `has_ip_plan` | boolean | Y | มีแผนปรับปรุง (IP) หรือไม่ | `true` |
| 8 | `tracked_6_months` | boolean | Y | สถานะติดตาม IP รอบ 6 เดือน | `true` |
| 9 | `tracked_9_months` | boolean | Y | สถานะติดตาม IP รอบ 9 เดือน | `false` |
| 10 | `tracked_12_months` | boolean | Y | สถานะติดตาม IP รอบ 12 เดือน | `false` |

---

## Facts

### `dwh.fact_dashboard_drilldown`

**คำอธิบาย:** ข้อมูลรวมสถานะ AUN-QA และแผนปรับปรุง (IP) สำหรับ Dashboard แยกตามรายหลักสูตรและปีการศึกษา  
**Source:** `erp_qa.v_dashboard_drilldown_combined`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `drilldown_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2569` |
| `is_self_completed` | BOOLEAN | Y | - | `true` = ส่งเล่ม SAR แล้ว | `true` |
| `is_evaluator_completed` | BOOLEAN | Y | - | `true` = กรรมการตรวจเสร็จแล้ว | `false` |
| `has_ip_plan` | BOOLEAN | Y | - | `true` = มีการสร้างแผน IP ในระบบแล้ว | `true` |
| `tracked_6_months` | BOOLEAN | Y | - | `true` = ติดตาม IP รอบ 6 เดือนแล้ว | `true` |
| `tracked_9_months` | BOOLEAN | Y | - | `true` = ติดตาม IP รอบ 9 เดือนแล้ว | `false` |
| `tracked_12_months` | BOOLEAN | Y | - | `true` = ติดตาม IP รอบ 12 เดือนแล้ว | `false` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_dashboard_drilldown (
    drilldown_key          SERIAL   PRIMARY KEY,
    program_key            INTEGER  REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year          INTEGER  NOT NULL,
    is_self_completed      BOOLEAN,
    is_evaluator_completed BOOLEAN,
    has_ip_plan            BOOLEAN,
    tracked_6_months       BOOLEAN,
    tracked_9_months       BOOLEAN,
    tracked_12_months      BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_dashboard_drilldown
    ON dwh.fact_dashboard_drilldown (program_key, academic_year);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# รันเฉพาะ dashboard drilldown
python -m etlv2.main --fact fact_dashboard_drilldown

# รันเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_dashboard_drilldown --year 2569

# รันทั้งชุด AUNQA (แนะนำ — dim ก่อน แล้วตาม fact ทั้งหมด)
python -m etlv2.main --dim dim_aunqa_program \
  --fact fact_aunqa_assessment_status \
  --fact fact_ip_tracking_status \
  --fact fact_dashboard_drilldown

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Filter | หมายเหตุ |
|---|---|---|---|
| `fact_dashboard_drilldown` | DELETE + INSERT | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

### ความสัมพันธ์กับตารางอื่น

```
dwh.dim_aunqa_program          ←── program_key (FK)
  └── program_name, faculty_name, faculty_code   (JOIN เพื่อ label)

dwh.fact_aunqa_assessment_status  (grain: program × year × round)
dwh.fact_ip_tracking_status       (grain: program × year × report_id)
dwh.fact_dashboard_drilldown      (grain: program × year)  ← ตัวนี้
```

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_dashboard_drilldown`

| drilldown_key | program_key | academic_year | is_self_completed | is_evaluator_completed | has_ip_plan | tracked_6_months | tracked_9_months | tracked_12_months |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2569 | true | false | true | true | false | false |
| 2 | 2 | 2569 | true | true | true | true | true | false |
| 3 | 3 | 2569 | false | false | false | false | false | false |
| 4 | 1 | 2568 | true | true | true | true | true | true |

### ตัวอย่าง Query สำหรับ Dashboard

```sql
SELECT
    p.program_name,
    p.faculty_name,
    f.academic_year,
    f.is_self_completed,
    f.is_evaluator_completed,
    f.has_ip_plan,
    f.tracked_6_months,
    f.tracked_9_months,
    f.tracked_12_months
FROM dwh.fact_dashboard_drilldown f
JOIN dwh.dim_aunqa_program p ON p.program_key = f.program_key
WHERE f.academic_year = 2569
ORDER BY p.faculty_name, p.program_name;
```

---

## หมายเหตุ (Notes)

- ตารางนี้เป็น **denormalized dashboard fact** — grain กว้างกว่า `fact_aunqa_assessment_status` (ไม่แยก assessment_round) และ `fact_ip_tracking_status` (ไม่แยก report_id)
- `program_name` และ `faculty_name` ไม่เก็บซ้ำในตาราง fact — ใช้ JOIN กับ `dim_aunqa_program` แทน
- แถวที่ `academic_year IS NULL` จะถูก skip โดย ETL พร้อม log warning
- ลำดับการโหลดที่ถูกต้อง: `dim_aunqa_program` → `fact_aunqa_assessment_status` → `fact_ip_tracking_status` → `fact_dashboard_drilldown`
