# IP Tracking Data Warehouse — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_qa.qa_reports` + `erp_qa.qa_improvement_plan_tracking` (via `erp_qa.v_ip_tracking_status`)  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_qa.qa_reports ──────────────────┐
                                     ├── erp_qa.v_ip_tracking_status
erp_qa.qa_improvement_plan_tracking ─┘
          │
          └─── all rows ───────────────► dwh.fact_ip_tracking_status
                                              (joined to dim_aunqa_program
                                               via program_code → program_key)
```

**วัตถุประสงค์:** ติดตามความคืบหน้าของแผนปรับปรุง (Improvement Plan - IP) ซึ่งเป็นขั้นตอนหลังจากตรวจประเมิน AUN-QA เสร็จแล้ว

**Grain:** `fact_ip_tracking_status` = 1 row per program × academic_year × report_id

> **Dimension ที่ใช้ร่วม:** `dwh.dim_aunqa_program` (สร้างโดย ETL ชุด AUNQA — ไม่มี dimension ใหม่)

---

## Source View

### `erp_qa.v_ip_tracking_status`

| # | Field | Type | Nullable | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| 1 | `program_code` | character varying | Y | รหัสหลักสูตร (สกัดออกมาจาก report_id) | `10101000` |
| 2 | `academic_year` | integer | Y | ปีการศึกษาของแผน IP | `2568` |
| 3 | `report_id` | character varying | Y | รหัสรายงาน IP เต็ม (รูปแบบ: `IP-รหัสหน่วยงาน-ปี-รอบ`) | `IP-10101000-2568-3` |
| 4 | `has_ip_plan` | boolean | Y | `true` = มีการสร้างแผนปรับปรุงในระบบแล้ว | `true` |
| 5 | `tracked_6_months` | boolean | Y | `true` = มีการติดตามผลรอบ 6 เดือนแล้ว | `true` |
| 6 | `tracked_9_months` | boolean | Y | `true` = มีการติดตามผลรอบ 9 เดือนแล้ว | `false` |
| 7 | `tracked_12_months` | boolean | Y | `true` = มีการติดตามผลรอบ 12 เดือนแล้ว | `false` |

---

## Facts

### `dwh.fact_ip_tracking_status`

**คำอธิบาย:** สถานะและความคืบหน้าของแผนปรับปรุง (IP) แยกตามรายหลักสูตร ปีการศึกษา และรหัสรายงาน  
**Source:** `erp_qa.v_ip_tracking_status`  
**Strategy:** DELETE + INSERT แบบ incremental ตาม `academic_year` (หรือ full reload หากไม่ระบุปี)  
**Grain:** 1 row per program × academic_year × report_id

| Column | Type | Nullable | Key | คำอธิบาย | ตัวอย่าง |
|---|---|---|---|---|---|
| `ip_tracking_key` | SERIAL | NOT NULL | PK | Surrogate key (DWH, auto-increment) | `1` |
| `program_key` | INTEGER | Y | FK → dim_aunqa_program | อ้างอิงหลักสูตร | `1` |
| `academic_year` | INTEGER | NOT NULL | - | ปีการศึกษา (พ.ศ.) | `2568` |
| `report_id` | VARCHAR(100) | NOT NULL | NK | รหัสรายงาน IP (รูปแบบ: `IP-<code>-<year>-<round>`) | `IP-10101000-2568-3` |
| `has_ip_plan` | BOOLEAN | Y | - | `true` = มีการสร้างแผนปรับปรุงในระบบแล้ว | `true` |
| `tracked_6_months` | BOOLEAN | Y | - | `true` = มีการติดตามผลรอบ 6 เดือนแล้ว | `true` |
| `tracked_9_months` | BOOLEAN | Y | - | `true` = มีการติดตามผลรอบ 9 เดือนแล้ว | `false` |
| `tracked_12_months` | BOOLEAN | Y | - | `true` = มีการติดตามผลรอบ 12 เดือนแล้ว | `false` |

**DDL:**
```sql
CREATE TABLE IF NOT EXISTS dwh.fact_ip_tracking_status (
    ip_tracking_key    SERIAL        PRIMARY KEY,
    program_key        INTEGER       REFERENCES dwh.dim_aunqa_program(program_key),
    academic_year      INTEGER       NOT NULL,
    report_id          VARCHAR(100)  NOT NULL,
    has_ip_plan        BOOLEAN,
    tracked_6_months   BOOLEAN,
    tracked_9_months   BOOLEAN,
    tracked_12_months  BOOLEAN
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fact_ip_tracking
    ON dwh.fact_ip_tracking_status (program_key, academic_year, report_id);
```

---

## ETL Pipeline

### การรัน ETL

```bash
# โหลด IP tracking (ต้องรัน dim_aunqa_program ก่อนหากยังไม่มีข้อมูล)
python -m etlv2.main --fact fact_ip_tracking_status

# โหลดเฉพาะปีการศึกษาที่ต้องการ
python -m etlv2.main --fact fact_ip_tracking_status --year 2568

# โหลดพร้อมกับ dim_aunqa_program
python -m etlv2.main --dim dim_aunqa_program --fact fact_ip_tracking_status

# โหลดพร้อมกับ ETL ทั้งหมด
python -m etlv2.main
```

### Load Strategy

| Table | Strategy | Filter | หมายเหตุ |
|---|---|---|---|
| `fact_ip_tracking_status` | DELETE + INSERT | `academic_year` (ถ้าระบุ) หรือ full reload | ต้องมี `dim_aunqa_program` ก่อน |

---

## ตัวอย่างข้อมูล (Sample Data)

### `dwh.fact_ip_tracking_status`

| ip_tracking_key | program_key | academic_year | report_id | has_ip_plan | tracked_6_months | tracked_9_months | tracked_12_months |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2568 | `IP-10101000-2568-3` | true | true | false | false |
| 2 | 2 | 2568 | `IP-10102000-2568-3` | true | true | true | false |
| 3 | 1 | 2567 | `IP-10101000-2567-3` | true | true | true | true |
| 4 | 3 | 2568 | `IP-10103000-2568-3` | false | false | false | false |

---

## หมายเหตุ (Notes)

- `report_id` มีรูปแบบ `IP-<program_code>-<academic_year>-<round>` เช่น `IP-10101000-2568-3`
- `has_ip_plan = false` หมายความว่ายังไม่มีการสร้างแผนปรับปรุง ซึ่งทำให้ tracked_* ทั้งหมดจะเป็น `false` ด้วย
- การติดตามผลมี 3 รอบ (**6**, **9**, **12** เดือน) ซึ่งสอดคล้องกับรอบการประเมินของ AUN-QA
- แถวที่ `academic_year IS NULL` หรือ `report_id IS NULL` จะถูก skip โดย ETL พร้อม log warning
- `program_key` อ้างอิงจาก `dwh.dim_aunqa_program` ซึ่งต้องโหลดก่อน (`--dim dim_aunqa_program`)
