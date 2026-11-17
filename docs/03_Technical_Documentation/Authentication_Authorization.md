# Authentication and Authorization

## Implementation (technical)

- Auth: JWT login / OTP flows under `backend/app/api` and `backend/app/services`
- Permission matrix: `backend/app/permissions/matrix.py`
- Frontend role portals: `src/Routes/*`, `src/context/AuthContext.jsx`, sidebars under `src/Common/CommonSidebar`

## Client requirements

Role responsibilities and Create/Receive expectations live under `docs/01_Client_Requirements/Role_Requirements/`. Mark each item Confirmed / Pending / Implemented / Verified separately from code presence.
