Phath 2 ครงสร้างที่เราจะ Lock คือ:

pms_platform
│
├── tenants
│
├── organizations
│
├── properties
│      │
│      ├── property_database_connections
│      │
│      ├── property_provisionings
│      │
│      └── property_database_versions
│
├── pms_property_templates
│      │
│      └── pms_property_template_versions
│
├── subscriptions
├── licenses
├── modules
└── ...


Flow ที่เราจะใช้จริง ตอนนี้ถึงขั้นตอนนี้แล้วซึ่ง จะ Up to github v.1

Customer Register / Purchase
          │
          ▼
       Tenant
          │
          ▼
    Organization
          │
          ▼
       Property
          │
          ▼
 Select Template Version
          │
          ▼
 property_provisionings
          │
          ├── Create Database
          ├── Clone Template
          ├── Migration
          ├── Seed
          ├── Module Setup
          └── Test Connection
                    │
                    ▼
             SUCCESS
               /     \
              ▼       ▼
property_database_  property_database_
connections         versions
              │
              ▼
       pms_property_101
