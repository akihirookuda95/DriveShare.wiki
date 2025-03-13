```
routes
├── id (PK)
├── title
├── description
├── start_latitude
├── start_longitude
├── end_latitude
├── end_longitude
├── route_path (JSON)
├── created_at
└── updated_at

waypoints
├── id (PK)
├── route_id (FK)
├── order
├── latitude
└── longitude

photos
├── id (PK)
├── route_id (FK)
├── file_path
├── caption
└── uploaded_at
```