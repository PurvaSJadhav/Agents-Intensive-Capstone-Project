# 🥗 **FeedingHands – AI Agent System to Reduce Food Wastage**

![Badge](/cover%20thumbnail.jpg)
---

## 🚀 **Overview**

**FeedingHands** is an AI-powered **multi-agent system** that connects surplus food donors (restaurants, canteens, events, hostels) with NGOs in real time.  
Using **Google Gemini**, structured extraction, NGO ranking, routing logic, and impact logging, the system ensures **no edible food goes to waste**.

---

## 🧠 **What This System Does**

### 🔹 **1. Donor Intake Agent**
Converts messy donor text into structured JSON:
- Food type  
- Quantity (plates → kg)  
- Expiry time  
- Location  
- Notes  

---

### 🔹 **2. NGO Matching Agent**
Ranks the **top 3 NGOs** using:
- Haversine distance  
- Food compatibility  
- Capacity need  
- Operating times  
- LLM‑generated reasoning  

---

### 🔹 **3. Logistics Planning Agent**
Creates human-readable action steps:
- Pickup timing  
- Routing  
- Delivery plan  
- Instructions for volunteers  

---

### 🔹 **4. Impact & Analytics Agent**
Tracks:
- Total food saved  
- Meals served  
- NGOs supported  
- CO₂ prevented  
- Natural‑language summary  

---

## 🧱 **Architecture Diagram**

![Badge](/agent%20mindmap.png)

---

## ✨ **Why FeedingHands Matters**
- Reduces real food wastage
- Helps NGOs serve more people
- Automates manual WhatsApp/call-based coordination
- Transparent, explainable AI reasoning
- Scalable to multiple cities & NGOs
