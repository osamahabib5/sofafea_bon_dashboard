# SOFAFEA Dashboard - Configuration Guide

## Setup Instructions

### 1. Prerequisites
- Python 3.8 or higher
- PostgreSQL Azure instance with the soldiers dataset
- pip package manager

### 2. Installation

#### Clone/Download the Project
```bash
cd d:\North_American_Management_Work\dashboard_sofafea_Website
```

#### Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Database Connection

Create a file named `.streamlit/secrets.toml` in your project directory:

```
mkdir .streamlit
```

Then create `d:\North_American_Management_Work\dashboard_sofafea_Website\.streamlit\secrets.toml` with the following content:

```toml
db_host = "your-azure-postgresql-host.postgres.database.azure.com"
db_user = "your_username@servername"
db_password = "your_password"
db_name = "your_database_name"
db_port = 5432
```

### 4. Database Table Structure

Ensure your PostgreSQL table is named `black_loyalist_directory` in the `public` schema with the following columns:

```sql
CREATE TABLE IF NOT EXISTS public.black_loyalist_directory (
    id SERIAL PRIMARY KEY,
    book VARCHAR(255),
    first_name VARCHAR(255),
    surname VARCHAR(255),
    ship_name VARCHAR(255),
    notes TEXT,
    ship_notes TEXT,
    birthdate DATE,
    gender VARCHAR(50),
    race VARCHAR(255),
    ethnicity VARCHAR(255),
    origin VARCHAR(255),
    city VARCHAR(255),
    county VARCHAR(255),
    state VARCHAR(255),
    landmark VARCHAR(255),
    country VARCHAR(255),
    areas_for_coordinates TEXT,
    departure_coordinates TEXT,
    departure_port VARCHAR(255),
    departure_date DATE,
    arrival_port VARCHAR(255),
    arrival_port_country VARCHAR(255),
    arrival_coordinates TEXT,
    father_first_name VARCHAR(255),
    father_surname VARCHAR(255),
    mother_first_name VARCHAR(255),
    mother_surname VARCHAR(255),
    ref_page VARCHAR(255),
    commander VARCHAR(255),
    enslaver VARCHAR(255),
    primary_source_1 TEXT,
    primary_source_2 TEXT,
    embedding TEXT
);
```

### 5. Running the Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

## Features

### 🔍 Search Soldiers
- Search soldiers by surname (case-insensitive, partial match)
- View complete soldier information including:
  - Personal details (name, birthdate, gender, race, ethnicity)
  - Origin information (city, county, state, country, landmark)
  - Departure details (port, date)
  - Arrival details (port, country)
  - Family information (parents' names)
  - References (book, page number)
  - Additional notes

### 🗺️ Journey Map
- Interactive map showing soldier origins and destinations
- Green markers: Departure locations
- Red markers: Arrival locations
- Blue lines: Journey routes
- Filter by surname to view specific soldier journeys
- Hover over markers for quick information

### 📊 Database Overview
- Total soldier count
- Statistics on coordinate coverage
- Top origin countries chart
- Top arrival ports chart
- Filterable data table with all records

## Coordinate Handling Logic

### Departure Coordinates
1. If `departure_coordinates` contains multiple values (separated by `|`):
   - Parse all available coordinates
   - Use `city`, `county`, `state`, `country`, and `landmark` as the source of truth
   - Select the coordinate that best matches the location information
2. If no matching coordinates exist:
   - Use geopy/Nominatim to geocode the location based on city, county, state, country
3. The `areas_for_coordinates` column maps each coordinate to its location name

### Arrival Coordinates
1. Use the provided `arrival_coordinates` if available
2. If not available, geocode using `arrival_port` and `arrival_port_country`

## API Usage Notes

### Geopy/Nominatim
- Uses OpenStreetMap's Nominatim service
- Requests are cached for 1 hour
- Includes 1-second delay between requests to be respectful to the API
- No API key required

## Troubleshooting

### Database Connection Failed
- Verify Azure PostgreSQL credentials in `.streamlit/secrets.toml`
- Check firewall rules allow your IP
- Ensure port 5432 is accessible

### Coordinates Not Showing
- Check that `departure_coordinates` and `arrival_coordinates` are in "lat,lon" format
- Verify `areas_for_coordinates` has matching number of entries
- Review coordinate parsing by checking the soldier search results

### Slow Performance
- First-time geocoding can be slow due to API calls
- Subsequent searches are cached
- Consider pre-geocoding missing coordinates in the database

## File Structure

```
d:\North_American_Management_Work\dashboard_sofafea_Website\
├── app.py                    # Main Streamlit application
├── db_connection.py          # Database connection module
├── coordinate_utils.py       # Coordinate parsing and geocoding
├── requirements.txt          # Python dependencies
├── .streamlit/
│   └── secrets.toml         # Database credentials (create this)
└── README.md                # This file
```

## Customization

### Changing Colors
Edit the map marker colors in `app.py`:
- Green markers: Change `color='green'` in the departure marker section
- Red markers: Change `color='red'` in the arrival marker section
- Blue lines: Change `color='blue'` in the PolyLine section

### Adding More Statistics
Expand the Database Overview section to include:
- Gender distribution
- Ships used
- Time periods
- Migration patterns

### Adjusting Map Default Location
In `app.py`, modify the initial map center:
```python
m = folium.Map(
    location=[20, 0],  # Change these coordinates
    zoom_start=3,
    tiles="OpenStreetMap"
)
```

## Performance Tips

1. **Caching**: Database queries are cached where appropriate
2. **Lazy Loading**: Data is only loaded when needed
3. **Coordinates**: Geocoded results are cached for 1 hour
4. **Database Indexes**: Add indexes to frequently searched columns:
   ```sql
   CREATE INDEX idx_surname ON public.black_loyalist_directory(surname);
   CREATE INDEX idx_country ON public.black_loyalist_directory(country);
   CREATE INDEX idx_departure_port ON public.black_loyalist_directory(departure_port);
   ```

## Data Format Requirements

### Multiple Coordinates Format
```
departure_coordinates: "40.7128,-74.0060|51.5074,-0.1278|48.8566,2.3522"
areas_for_coordinates: "New York|London|Paris"
```

### Single Coordinates
```
arrival_coordinates: "35.6762,139.6503"
```

## Support

For issues or questions:
1. Check database connectivity
2. Verify coordinate format in source data
3. Review logs in terminal where streamlit is running
4. Check `.streamlit/secrets.toml` configuration
# sofafea_bon_dashboard
