# CivicSense India - Architecture & Implementation Plan

## 1. System Overview
CivicSense India is a citizen-focused platform for reporting, tracking, and visualizing civic issues (roads, waste, sanitation, etc.) on an interactive map. It uses geospatial data to generate "Quality of Life" metrics and rankings for wards, cities, and constituencies.

**Core Value Proposition:** Transparency, Analytics, and Citizen Empowerment (Not a government grievance portal).

## 2. Tech Stack

### Frontend
- **Framework:** Next.js (App Router)
- **Language:** TypeScript (Recommended for scale) or JavaScript
- **Styling:** Tailwind CSS (Vanilla CSS where needed for custom map overlays)
- **Maps:** Leaflet (via React-Leaflet) or Mapbox GL JS (using free tier/tokens). *Decision: Leaflet is chosen for initial cost-effectiveness and open-source nature, unless 3D heatmaps require Mapbox.*
- **State Management:** React Context / Zustand (for simple global state) + SWR/TanStack Query (for data fetching).

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL with PostGIS extension (for robust geospatial queries).
- **Auth:** JWT (JSON Web Tokens).
- **Validation:** Joi or Zod.
- **File Storage:** AWS S3 or compatible Object Storage (MinIO/DigitalOcean Spaces).

### Infrastructure
- **Containerization:** Docker (optional, good for deployment).
- **CI/CD:** GitHub Actions (future scope).

## 3. Database Schema (PostgreSQL + PostGIS)

```sql
-- Enable PostGIS
CREATE EXTENSION IF NOT EXISTS postgis;

-- Users Table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'citizen', -- 'citizen', 'moderator', 'admin'
    is_trusted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Locations/Regions (Static or imported data for Cities, Wards, Constituencies)
-- Note: Admin boundaries usually imported from Shapefiles/GeoJSON. 
-- For simplicity, we store specific location metadata here or rely on spatial queries on the complaints directly for heatmaps.

-- Categories
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL, -- e.g., 'Cleanliness', 'Roads'
    slug VARCHAR(50) UNIQUE NOT NULL,
    description TEXT
);

-- Complaints/Reports
CREATE TABLE reports (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    category_id INTEGER REFERENCES categories(id),
    description TEXT, -- Max 300 chars
    severity VARCHAR(20) DEFAULT 'medium', -- 'low', 'medium', 'high'
    status VARCHAR(20) DEFAULT 'open', -- 'open', 'verified', 'resolved', 'rejected'
    is_anonymous BOOLEAN DEFAULT FALSE,
    
    -- Geospatial Data
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    location GEOMETRY(POINT, 4326), -- PostGIS Point
    
    -- Metadata
    address_text TEXT, -- Reverse geocoded address
    city VARCHAR(100),
    state VARCHAR(100),
    ward VARCHAR(100),
    
    upvotes INTEGER DEFAULT 0,
    downvotes INTEGER DEFAULT 0,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Report Images
CREATE TABLE report_images (
    id SERIAL PRIMARY KEY,
    report_id INTEGER REFERENCES reports(id) ON DELETE CASCADE,
    image_url TEXT NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE
);

-- Votes/Interactions (to prevent multiple votes)
CREATE TABLE report_votes (
    id SERIAL PRIMARY KEY,
    report_id INTEGER REFERENCES reports(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id),
    vote_type VARCHAR(10) -- 'up', 'down'
);

-- Indexes for performance
CREATE INDEX idx_reports_location ON reports USING GIST (location);
CREATE INDEX idx_reports_category ON reports (category_id);
CREATE INDEX idx_reports_status ON reports (status);
```

## 4. API Routes (REST - Express)

### Auth
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Reports
- `POST /api/reports` (Multipart form-data: images + fields)
- `GET /api/reports` (Query params: lat, lng, radius, city, category, time_range)
- `GET /api/reports/:id`
- `PATCH /api/reports/:id/vote` (Upvote/Downvote)
- `PATCH /api/reports/:id/status` (Mod only)

### Stats & Rankings
- `GET /api/stats/heatmap` (Returns GeoJSON points/weights)
- `GET /api/stats/rankings` (Returns top/bottom cities/wards based on CQI)
- `GET /api/stats/dashboard` (Category breakdown, trends)

## 5. Ranking Logic (Civic Quality Index - CQI)
*Calculated periodically or on-the-fly for cached views.*

**Formula:**
`Score = 100 - ( (Weighted_Complaint_Count / Population_Factor) * Normalization_Constant )`

Where `Weighted_Complaint_Count` uses weights:
- Cleanliness: 1.0 (Base)
- Roads: 1.0
- Waste: 0.8
- Utilities: 0.8

*Decay Factor:* Older complaints contribute less to the negative score (e.g., -50% weight after 30 days).

## 6. Folder Structure

```
civic-sense-india/
├── backend/
│   ├── src/
│   │   ├── config/ (db, env)
│   │   ├── controllers/ (logic)
│   │   ├── middleware/ (auth, upload)
│   │   ├── models/ (DB queries)
│   │   ├── routes/ (API definitions)
│   │   ├── services/ (business logic, S3, ranking calc)
│   │   ├── utils/
│   │   └── app.js
│   ├── .env
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/ (Next.js App Router)
│   │   │   ├── dashboard/
│   │   │   ├── map/
│   │   │   ├── report/
│   │   │   ├── login/
│   │   │   └── page.tsx (Landing)
│   │   ├── components/
│   │   │   ├── map/ (LeafletMap, HeatmapLayer)
│   │   │   ├── ui/ (Button, Card, Modal provided by design system)
│   │   │   └── forms/ (ComplaintForm)
│   │   ├── lib/ (API client, utils)
│   │   └── styles/
│   ├── next.config.js
│   ├── tailwind.config.ts
│   └── package.json
└── README.md
```

## 7. Implementation Roadmap
1. **Setup:** Initialize Git, Frontend, Backend folders.
2. **Backend Foundation:** Express server, Postgres connection, Auth Routes.
3. **Database:** Run migration/init script.
4. **Frontend Foundation:** Next.js setup, Tailwind, Basic Layout.
5. **Map Feature:** Integrate Leaflet, display base map.
6. **Reporting Feature:** Backend upload endpoint, Frontend form with Geolocation.
7. **Visualization:** Fetch reports from backend, plot markers/heatmap.
8. **Rankings:** Implement CQI logic and Dashboard pages.
