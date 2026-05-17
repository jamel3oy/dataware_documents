# HR Data Warehouse — Data Dictionary

**Schema:** `dwh`  
**Source System:** `erp_hr.*` + `erp_organization."OrgUnits"`  
**Updated:** 2026-05-17

---

## ภาพรวม (Overview)

```
erp_hr."StaffType"          →  dim_staff_type
erp_hr."PositionType"       →  dim_position_type
erp_hr."Position"           →  dim_position
erp_hr."REF_TeachLevel"     →  dim_education_level
erp_hr."StaffStatus"        →  dim_staff_status
dwh.dim_date                   (ใช้ของเดิม)
dwh.dim_org                    (ใช้ของเดิม)

erp_hr."HR_StaffView"
  + erp_hr."HR_Staff_HighestEducation"
  + erp_hr."WorkHistory"      →  fact_hr_headcount_snapshot

erp_hr."ManpowerFramework"
  + erp_organization."OrgUnits" →  fact_hr_vacancy_snapshot
```

---

## Dimensions

### `dwh.dim_staff_type`
**คำอธิบาย:** ประเภทบุคลากร  
**Source:** `erp_hr."StaffType"`  
**Strategy:** UPSERT ON CONFLICT (staff_type_id)

| Column | Type | Nullable | คำอธิบาย |
|---|---|---|---|
| `staff_type_key` | BIGINT | NOT NULL | Surrogate key (DWH, auto-increment) |
| `staff_type_id` | INTEGER | NOT NULL | รหัสประเภทบุคลากร (source PK) |
| `staff_type_name` | VARCHAR(100) | NOT NULL | ชื่อประเภทบุคลากร |

**ตัวอย่างข้อมูล:**

| staff_type_id | staff_type_name |
|---|---|
| 1 | ข้าราชการ |
| 2 | พนักงานมหาวิทยาลัย |
| 3 | พนักงานราชการ |

---

### `dwh.dim_position_type`
**คำอธิบาย:** ประเภทตำแหน่ง (สายวิชาการ / สนับสนุน / บริหาร)  
**Source:** `erp_hr."PositionType"`  
**Strategy:** UPSERT ON CONFLICT (position_type_id)

| Column | Type | Nullable | คำอธิบาย |
|---|---|---|---|
| `position_type_key` | BIGINT | NOT NULL | Surrogate key (DWH, auto-increment) |
| `position_type_id` | INTEGER | NOT NULL | รหัสประเภทตำแหน่ง (source PK) |
| `position_type_name` | VARCHAR(100) | NOT NULL | ชื่อประเภทตำแหน่ง |

**หมายเหตุ:** Dashboard "ตำแหน่งวิชาการ" กรองด้วย `position_type_id IN (1, 2)`

---

### `dwh.dim_position`
**คำอธิบาย:** ตำแหน่งงาน  
**Source:** `erp_hr."Position"`  
**Strategy:** UPSERT ON CONFLICT (position_id)

| Column | Type | Nullable | คำอธิบาย |
|---|---|---|---|
| `position_key` | BIGINT | NOT NULL | Surrogate key (DWH, auto-increment) |
| `position_id` | INTEGER | NOT NULL | รหัสตำแหน่ง (source PK) |
| `position_name` | VARCHAR(255) | NOT NULL | ชื่อตำแหน่ง |

---

### `dwh.dim_education_level`
**คำอธิบาย:** ระดับการศึกษา (ใช้หาวุฒิสูงสุดของบุคลากร)  
**Source:** `erp_hr."REF_TeachLevel"`  
**Strategy:** UPSERT ON CONFLICT (degree_code)

| Column | Type | Nullable | คำอธิบาย |
|---|---|---|---|
| `education_level_key` | BIGINT | NOT NULL | Surrogate key (DWH, auto-increment) |
| `degree_code` | VARCHAR(10) | NOT NULL | รหัสระดับการศึกษา (teach_level_id) |
| `degree_name` | VARCHAR(255) | NOT NULL | ชื่อระดับการศึกษา (teach_level_name) |
| `degree_order` | SMALLINT | NOT NULL | ลำดับความสูงของวุฒิ (degree::integer จาก source) |

**ตัวอย่างข้อมูล (degree_code ที่ใช้งาน):**

| degree_code | degree_name | degree_order |
|---|---|---|
| 00 | ต่ำกว่าปริญญาตรี | 0 |
| 20 | ปริญญาตรี | 20 |
| 30 | ปริญญาโท | 30 |
| 40 | ปริญญาเอก | 40 |
| 60 | หลังปริญญาเอก | 60 |

---

### `dwh.dim_staff_status`
**คำอธิบาย:** สถานะบุคลากร (ปฏิบัติงาน / ลาออก / เกษียณ ฯลฯ)  
**Source:** `erp_hr."StaffStatus"`  
**Strategy:** UPSERT ON CONFLICT (status_id)

| Column | Type | Nullable | คำอธิบาย |
|---|---|---|---|
| `staff_status_key` | BIGINT | NOT NULL | Surrogate key (DWH, auto-increment) |
| `status_id` | INTEGER | NOT NULL | รหัสสถานะ (stfstaid) |
| `status_name` | VARCHAR(100) | NOT NULL | ชื่อสถานะ (stfstaname) |
| `is_active_flag` | BOOLEAN | NOT NULL | TRUE = status_id IN (1, 5) = ยังปฏิบัติงาน |

**Business Rule:** `is_active_flag = TRUE` ใช้กรองบุคลากรที่ยังทำงานอยู่ในทุก dashboard

---

## Facts

### `dwh.fact_hr_headcount_snapshot`
**คำอธิบาย:** Snapshot บุคลากรรายเดือน — 1 row ต่อ staff ต่อ snapshot date  
**Source:** `erp_hr."HR_StaffView"` + `erp_hr."HR_Staff_HighestEducation"` + `erp_hr."WorkHistory"`  
**Strategy:** DELETE per snapshot_date_key แล้ว INSERT ใหม่ (monthly refresh)  
**Grain:** staff × snapshot_date

| Column | Type | Nullable | FK | คำอธิบาย |
|---|---|---|---|---|
| `headcount_fact_key` | BIGINT | NOT NULL | — | Surrogate PK (auto-increment) |
| `snapshot_date_key` | INTEGER | NOT NULL | → dim_date | วันที่ snapshot (ปกติ month-end) |
| `org_key` | BIGINT | NOT NULL | → dim_org | หน่วยงาน (faculty_id) |
| `staff_type_key` | BIGINT | NULL | → dim_staff_type | ประเภทบุคลากร |
| `position_type_key` | BIGINT | NULL | → dim_position_type | ประเภทตำแหน่ง |
| `position_key` | BIGINT | NULL | → dim_position | ตำแหน่งงาน |
| `education_level_key` | BIGINT | NULL | → dim_education_level | ระดับการศึกษาสูงสุด |
| `staff_status_key` | BIGINT | NOT NULL | → dim_staff_status | สถานะบุคลากร |
| `appointment_date_key` | INTEGER | NULL | → dim_date | วันแรกที่เข้าทำงาน (WorkHistory rn=1) |
| `retirement_date_key` | INTEGER | NULL | → dim_date | วันเกษียณ/ออก (WorkHistory ล่าสุด) |
| `salary_amount` | DECIMAL(18,2) | NULL | — | เงินเดือนรวมทุกประเภท (total_salary) |
| `is_active_flag` | BOOLEAN | NOT NULL | — | TRUE = staff_status IN (1, 5) |
| `source_staff_id` | INTEGER | NOT NULL | — | staff_id ต้นทาง (สำหรับ trace) |

**Indexes:**

| Index | Columns | จุดประสงค์ |
|---|---|---|
| `idx_fhhs_snapshot_date` | snapshot_date_key | filter ตามเดือน |
| `idx_fhhs_org` | org_key | group by หน่วยงาน |
| `idx_fhhs_staff_type` | staff_type_key | breakdown ประเภทบุคลากร |
| `idx_fhhs_position_type` | position_type_key | breakdown ประเภทตำแหน่ง |
| `idx_fhhs_position` | position_key | breakdown ตำแหน่ง |
| `idx_fhhs_education` | education_level_key | breakdown วุฒิการศึกษา |
| `idx_fhhs_staff_status` | staff_status_key | filter สถานะ |
| `idx_fhhs_is_active` | is_active_flag | filter active staff |
| `idx_fhhs_snapshot_active` | snapshot_date_key, is_active_flag | composite สำหรับ dashboard หลัก |

**Dashboard queries ที่รองรับ:**

| Dashboard | Query Pattern |
|---|---|
| บุคลากรทั้งหมด | `COUNT WHERE is_active_flag = TRUE` |
| อัตราการลาออก | `COUNT WHERE staff_status.status_id = 2` |
| ค่าใช้จ่ายบุคลากร (เดือน/ปี) | `SUM(salary_amount) WHERE is_active_flag = TRUE` |
| บุคลากรตามหน่วยงาน | `COUNT GROUP BY org_key` |
| บุคลากรตามสายงาน | `COUNT GROUP BY position_type_key` |
| บุคลากรตามคุณวุฒิ | `COUNT GROUP BY education_level_key` |
| บุคลากรตามประเภทบุคลากร | `COUNT GROUP BY staff_type_key` |
| ตำแหน่งวิชาการ | `COUNT GROUP BY position_key WHERE position_type_id IN (1,2)` |

---

### `dwh.fact_hr_vacancy_snapshot`
**คำอธิบาย:** Snapshot อัตรากำลัง/อัตราว่างรายเดือน — 1 row ต่อ ManpowerFramework entry ต่อ snapshot date  
**Source:** `erp_hr."ManpowerFramework"` + `erp_organization."OrgUnits"`  
**Strategy:** DELETE per snapshot_date_key แล้ว INSERT ใหม่ (monthly refresh)  
**Grain:** manpower_framework_entry × snapshot_date

| Column | Type | Nullable | FK | คำอธิบาย |
|---|---|---|---|---|
| `vacancy_fact_key` | BIGINT | NOT NULL | — | Surrogate PK (auto-increment) |
| `snapshot_date_key` | INTEGER | NOT NULL | → dim_date | วันที่ snapshot (month-end) |
| `org_key` | BIGINT | NOT NULL | → dim_org | หน่วยงาน (faculty_id) |
| `position_type_key` | BIGINT | NULL | → dim_position_type | ประเภทตำแหน่ง (ถ้ามี) |
| `is_vacant_flag` | BOOLEAN | NOT NULL | — | TRUE = staff_status = 'ว่าง' |
| `position_count` | INTEGER | NOT NULL | — | จำนวนอัตรา (ปกติ = 1 ต่อ row) |
| `source_framework_id` | INTEGER | NULL | — | manpower_framework_id ต้นทาง |

**Indexes:**

| Index | Columns | จุดประสงค์ |
|---|---|---|
| `idx_fhvs_snapshot_date` | snapshot_date_key | filter ตามเดือน |
| `idx_fhvs_org` | org_key | group by หน่วยงาน |
| `idx_fhvs_is_vacant` | is_vacant_flag | filter อัตราว่าง |
| `idx_fhvs_position_type` | position_type_key | breakdown ประเภท |

**Dashboard queries ที่รองรับ:**

| Dashboard | Query Pattern |
|---|---|
| อัตราว่างทั้งหมด | `SUM(position_count) WHERE is_vacant_flag = TRUE` |
| ตำแหน่งว่างตามหน่วยงาน | `SUM(position_count) GROUP BY org_key WHERE is_vacant_flag = TRUE` |
| อัตรากำลังเทียบกับคนจริง | JOIN กับ `fact_hr_headcount_snapshot` GROUP BY org_key |

---

## ETL Load Order

```
1. dim_staff_status        (no dependencies)
2. dim_staff_type          (no dependencies)
3. dim_position_type       (no dependencies)
4. dim_position            (no dependencies)
5. dim_education_level     (no dependencies)
6. dim_org                 (existing — ต้อง load ก่อน)
7. dim_date                (existing — ต้อง load ก่อน)
──────────────────────────────────────────────
8. fact_hr_headcount_snapshot   (depends: 1-7)
9. fact_hr_vacancy_snapshot     (depends: 3, 6, 7)
```

## Refresh Schedule (แนะนำ)

| ตาราง | Frequency | Window |
|---|---|---|
| dim_* (HR) | Daily | ช่วงดึก |
| fact_hr_headcount_snapshot | Monthly | วันสุดท้ายของเดือน |
| fact_hr_vacancy_snapshot | Monthly | วันสุดท้ายของเดือน |
