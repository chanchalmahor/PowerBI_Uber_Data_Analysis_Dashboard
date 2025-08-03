# 🚖 Uber Trip Analysis Dashboard

## 📊 Project Overview
This project involves the development of an interactive **Power BI dashboard** to analyze Uber trip data. The analysis spans trip volume, booking value, distance, timing patterns, and vehicle usage across different locations and hours. This dashboard is aimed at helping Uber operations teams and data analysts uncover insights into rider behavior, peak demand, preferred locations, and revenue-generating trends.

---

---

## 📁 Project Files

- `superStore_sale.pbix` – Power BI dashboard (Analysis Overview)
- `./DataSets/Location Table.xlsx` – Dataset for Dashboard
- `./DataSets/Uber Trip Details.xlsx` – Excel file for Dataset
- `./DataSets/Datasets/Problem Statement.docx` – Problem Statement
- `./Dashboard_Image/Dashboard_1.png` – Uber Trip Analysis | Time Dashboard  screenshot
- `./Dashboard_Image/Dashboard_2.png` – Uber Trip Analysis | Details Dashboard
- `./Dashboard_Image/Dashboard_3.png` – Uber Trip Analysis | Details Dashboard
- `./Images/` – Used Images & Logo  in Dashboard 

---

## 🖼️ Dashboard Preview

### 🔹 Uber Trip Analysis | Overview Dashboard  
![Uber Overview](./Dashboard_Image/Dashboard_1.png)

### 🔹 Uber Trip Analysis | Time Dashboard    
![Uber Forecast](./Dashboard_Image/Dashboard_2.png)

### 🔹 Uber Trip Analysis | Details Dashboard  
![Uber Forecast](./Dashboard_Image/Dashboard_3.png)

---

---

## 🛠️ Tools Used
- **Power BI** – For data modeling, visualization, and dashboard creation.
- **Excel** / **CSV** – As source data format for importing trip and location records.
- **DAX** – Used for KPIs, conditional formatting, and calculated metrics.

---

## 🧮 Dataset Schema

### **Trip Details Table**
| Column Name           | Description                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| Trip ID               | Unique identifier for each trip                                             |
| Pickup Date/Time      | Timestamp of trip start                                                     |
| Vehicle               | Uber vehicle type (UberX, Comfort, Green, etc.)                             |
| Payment Type          | Mode of payment (Uber Pay, Cash, etc.)                                     |
| No. of Passengers     | Number of passengers in the trip                                            |
| Trip Distance         | Distance of the trip in miles                                               |
| Booking Value         | Fare charged for the trip                                                   |
| Pickup Location       | Location where the trip started                                             |
| Total Bookings        | Count of bookings for the specific pickup-location combo                    |

---

## 🔍 Key Insights

### ✅ **Overview Page**
- **Total Bookings**: `103.7K`
- **Total Booking Value**: `$1.6M`
- **Average Booking Value**: `$15.0`
- **Total Distance**: `349K miles`
- **Average Trip Time**: `16 min`

#### 📌 Highlights:
- Most Frequent **Pickup**: `Penn Station/Madison Sq West`
- Most Frequent **Drop-off**: `Upper East Side North`
- **Farthest Trip**: `Lower East Side → Crown Heights North (144.1 miles)`
- Preferred Vehicle: `UberX (38.7K bookings, $5.83M value)`

---

### 🕒 **Time Analysis**
- Peak booking hours: **7 AM to 7 PM**
- Peak booking days: **Saturday and Sunday**
- Busiest booking day: **Sunday (19.2K bookings)**

#### Heatmap: `Bookings by Hour & Day`
- Reveals highest usage between **08:00–18:00** across weekdays
- Morning surges visible post 6 AM

---

### 📋 **Details View**
- Granular data per trip
- 29 example entries with fields: Trip ID, Date, Hour, Vehicle, Payment, Passengers, Distance, Value, Location
- **Total**: `103,728 trips`, `$1.55M value`, `348,933.81 miles`

---

## 📌 Location Table Mapping
| Field          | Description                                      |
|----------------|--------------------------------------------------|
| LocationID     | Unique identifier for each zone/neighborhood     |
| Location       | Area where pickup/drop-off occurred              |
| City           | City name                                        |

---

## 📈 Use Cases
- Operational optimization (vehicle allocation)
- Surge pricing strategy
- Passenger behavior segmentation
- Revenue trend identification

---

## 👤 Author
**Chanchal Mahor**  
_Data Analyst | Power BI Developer_  
- 📧 chanchal01232@gmail.com

- 🔗 https://www.linkedin.com/in/chanchalmahor/ 
---

