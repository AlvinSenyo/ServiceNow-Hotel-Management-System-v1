# ServiceNow-Hotel-Management-System-v1
This project automates hotel guest registration and room allocation within the ServiceNow platform. It ensures data privacy by dynamically hiding occupied rooms from other guests while maintaining full visibility for administrators and available room tracking.


**Product:** ServiceNow ITSM / Custom App  
**Requirement:** Implement a secure registration form where guests can only see their assigned room or vacant rooms. Administrators must maintain full oversight of all allocations and amenity access.

---

## 📝 Project Overview
This project optimizes the **Hotel [u_hotel]** table by providing a contextual and secure user experience. Using a combination of **UI Policies** and **Client Scripts**, the system filters the form layout based on the logged-in user's identity. 

**Scenario:** If "Abraham Lincoln" is assigned to Room 2, he will see Room 2 (his assignment) and Room 3 (vacant), but Room 1 (occupied by Abel Tuter) will be completely hidden from his view.

---

## 🏛️ System Architecture
The solution is built using **ServiceNow Best Practices** for modern development:
* **RBAC (Role-Based Access Control):** Hardened security using custom roles and field-level ACLs.
* **Scripted UI Policies:** Advanced Javascript logic handles form visibility without server-side latency.
* **User Contextualization:** Session-based detection ensures the interface adapts to the individual user.

---

## 📂 File Inventory
* [Technical_Manual_v1](./Technical_Manual_v1.txt) - Detailed, click-by-click build guide for manual replication.
* [Hotel_Management_System_v1.xml](./Hotel_Management_System_v1.xml) - The portable Update Set containing the Table, Roles, ACLs, and Scripts.

| Variable / Field | Internal Name | Role |
| :--- | :--- | :--- |
| **Room 1** | `u_room_1` | Reference (`sys_user`) |
| **Room 2** | `u_room_2` | Reference (`sys_user`) |
| **Room 3** | `u_room_3` | Reference (`sys_user`) |
| **Amenities** | `u_gym`, `u_pool`, `u_kitchen` | Triggered by RBAC roles |

---

## 💡 Key Functions
* **Exclusive Visibility:** A loop-based script evaluates room occupants against the current user's Sys_ID.
* **Admin Override:** Ensures users with the `admin` role bypass visibility restrictions for maintenance.
* **Availability Logic:** Rooms where the value is `NULL` remain visible to all users to facilitate new bookings.

---

## 🛠️ The Logic

### 📜 Master Visibility Script (UI Policy)
This script runs **onLoad** with no conditions to ensure immediate form cleansing.

```javascript
/**
 * @description Master logic for Hotel Room Visibility.
 * @logic: 
 * 1. Admins see all rooms.
 * 2. Everyone sees Empty (unallocated) rooms.
 * 3. Occupants see ONLY their specific room.
 * 4. Occupied rooms belonging to others are HIDDEN.
 */
function onCondition() {
    var isAdmin = g_user.hasRole('admin');
    var me = g_user.getUserID();
    
    // Array of room field names for scalable processing
    var rooms = ['u_room_1', 'u_room_2', 'u_room_3'];

    for (var i = 0; i < rooms.length; i++) {
        var fieldName = rooms[i];
        var occupant = g_form.getValue(fieldName);

        // RULE 1: If user is Admin, show everything
        if (isAdmin) {
            g_form.setDisplay(fieldName, true);
        } 
        // RULE 2: If the room is empty (unallocated), show it to everyone
        else if (occupant == '' || occupant == null) {
            g_form.setDisplay(fieldName, true);
        }
        // RULE 3: If the room is mine, show it
        else if (occupant == me) {
            g_form.setDisplay(fieldName, true);
        }
        // RULE 4: If the room is occupied by someone else, hide it
        else {
            g_form.setDisplay(fieldName, false);
        }
    }
}
