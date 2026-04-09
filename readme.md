#  Comic-Con Parking System

##  Problem Statement

A large convention venue hosts Comic-Con India, where thousands of visitors arrive across multiple days for anime screenings, cosplay competitions, gaming showcases, creator meetups, merchandise zones, and panel discussions.

During the event, people arrive using bikes, cars, SUVs, cabs, and EV vehicles. The venue has a structured parking facility divided into multiple zones and levels. Some parking areas are reserved for cosplayers with props, exhibitors, creators, VIP guests, staff members, and EV charging vehicles.

Whenever a vehicle enters the parking facility, the system generates a parking ticket and assigns a suitable parking spot depending on vehicle type and availability. When the vehicle exits, the system records exit time and calculates the parking fee.

---

##  System Requirements

The venue management wants a system that can track:

- Vehicles entering the parking facility  
- Vehicle categories  
- Parking spot allocation  
- Reserved parking categories  
- Entry and exit timestamps  
- Parking sessions  
- Payment status  
- Spot availability across zones and levels  

This is a **multi-zone event parking system** where vehicle types, access categories, sessions, tickets, and payments must be modeled properly.

---


##  Design Approach

The system is designed using a **normalized ER model** with clear separation of concerns:

- **Vehicle & Category** → Defines types of vehicles  
- **Parking Zones & Levels** → Represents physical structure  
- **Parking Spots & Categories** → Handles allocation & reservation  
- **Parking Session** → Tracks entry and exit lifecycle  
- **Parking Ticket** → Issued at entry  
- **Payment** → Stores transaction details  

---

##  ER Diagram 

![ER Diagram](/image.png)

---

![ER Diagram](/ola.jpg)