# Elders Travel Itinerary Recommendation App (長青旅遊APP)

A senior-friendly Android application designed to help elderly users plan enjoyable, accessible, and personalized travel itineraries. The system integrates tourism data from the Industrial Technology Research Institute (ITRI), introduces a half-blind trip concept, and supports dynamic re-planning based on user conditions.

---

## ✨ Key Features

### 🟦 1. Half-Blind Trip (半盲旅)
A unique travel model inspired by “blind tours.”  
The app reveals only half of the itinerary, maintaining surprise and enjoyment while keeping the experience safe and comfortable for seniors.

### 🟦 2. Dynamic Itinerary Re-planning
If delays or physical discomfort occur, the app:
- Detects schedule delays  
- Sends caring reminders  
- Suggests optimized replacement itineraries  

### 🟦 3. Senior-Friendly UI/UX
Designed specifically for older adults:
- Large fonts  
- Large buttons  
- Simple layouts  
- Easy navigation  

### 🟦 4. Integrated Tourism Data (ITRI API)
Connects to the 工研院 i憩頭 API to obtain:
- Attraction details  
- Restaurants and shops  
- Travel routes  
- Recommended tours  

### 🟦 5. Travel Logging with Camera
Users can take photos directly within the app to document travel memories.

### 🟦 6. GPS Navigation with Google Maps
Provides one-tap navigation from the app to Google Maps for route guidance.

---

## 🛠 Tech Stack

### **Frontend (Android App)**
- Java  
- XML  
- Android Studio  
- Google Maps API  

### **Backend**
- PHP  
- MySQL  
- Apache  
- JSON for data exchange  

### **Machine Learning / Knowledge Rules**
- Weka  
- J48 Decision Tree  
- SMOTE oversampling  

---

## 🧠 System Architecture

1. **Android Client**
   - User login  
   - Viewing and selecting itineraries  
   - Photo capture  
   - Navigation  

2. **Backend Server**
   - PHP + MySQL  
   - Handles tourism data integration  
   - Generates dynamic itineraries  
   - Provides user-specific recommendations  

3. **Recommendation Logic**
   - Trained on senior attraction feedback  
   - Uses decision-tree-based knowledge rules  
   - Produces itinerary suitability scoring  

---

## 📱 Core User Flow

1. Register / Login  
2. Browse recommended itineraries  
3. Save trips to “My Trips”  
4. Begin the itinerary  
5. Navigate using GPS  
6. Receive reminders / dynamic re-planning  
7. Take photos to record the trip  
8. Complete the itinerary  

---

## 📊 Market Insight

- Taiwan’s aging population continues to grow  
- Few travel apps are designed specifically for seniors  
- Elder tourism is an emerging and underserved market  
- Strong potential for partnerships with care homes and local tour companies  

---

## 👥 Team Contribution

The project team collaborated across:
- Android app development  
- Backend PHP/MySQL development  
- Weka-based recommendation rule modeling  
- API integration with ITRI tourism data  

---

## 📌 Project Objectives

- Reduce the planning burden for older travelers  
- Provide joyful and safe travel experiences  
- Adapt itineraries in real-time when delays happen  
- Encourage seniors to explore and document their journeys  

---

## 🎯 Conclusion

This app demonstrates how user-centered design, data integration, and smart itinerary planning can meaningfully improve travel experiences for seniors. By combining half-blind trip concepts, dynamic scheduling, and a senior-friendly interface, the system offers a practical and innovative solution for the aging population.