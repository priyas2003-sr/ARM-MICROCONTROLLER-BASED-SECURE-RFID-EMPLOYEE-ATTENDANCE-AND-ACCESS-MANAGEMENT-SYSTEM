# ARM Microcontroller-Based Secure RFID Employee Attendance and Access Management System

A real-time embedded attendance and access management system developed using the **ARM7 LPC2129 microcontroller**, **EM-18 RFID reader**, and **DS1307 Real-Time Clock (RTC)**. The system reads an employee's unique RFID card ID, verifies whether the ID is authorized, obtains the current date and time, and communicates with a Linux PC for attendance processing and storage.

---

## 1. Problem Statement

Manual employee attendance and access recording can be time-consuming and may lead to errors. A reliable system is needed to identify employees, verify authorized cards, and record attendance events with the correct date and time.

The main challenges addressed by this project are:

- **Manual Attendance:** Recording attendance manually takes time and may result in incorrect entries.
- **Employee Identification:** The system needs a way to identify employees using their unique ID.
- **Access Verification:** Unauthorized RFID cards should not be treated as valid employee entries.
- **Date and Time Recording:** Attendance events need to be associated with the current date and time.
- **Attendance Storage:** Attendance information should be transferred to a computer for processing and storage.

---

## 2. Methodology & Hardware Overview

The system is built around the **LPC2129 ARM7 microcontroller**, which coordinates RFID identification, ID verification, real-time clock reading, and communication with a Linux PC.

Each employee is assigned a unique RFID card or tag. When the card is presented to the **EM-18 RFID reader**, the reader reads its unique ID and sends the data serially to the LPC2129 through **UART0**. The microcontroller compares the received ID with the authorized employee ID stored in the system.

For a valid ID, the LPC2129 obtains the current date and time from the **DS1307 RTC** through the **I2C interface**. The ID and time information are then transmitted to the Linux PC through serial communication using a USB-to-UART connection. The PC processes and stores the attendance information.

### Hardware Components & Their Roles

1. **LPC2129 ARM7 Microcontroller (Main Controller):**
   - **Role:** Acts as the brain of the system and coordinates all operations.
   - **Function:** Receives RFID data through UART0, verifies the employee ID, communicates with the DS1307 RTC through I2C, and sends information to the Linux PC.

2. **EM-18 RFID Reader:**
   - **Role:** Reads the unique identification number stored in an RFID card or tag.
   - **Function:** When an employee scans a card, the reader reads its ID and sends it serially to the LPC2129 through UART0.

3. **RFID Card / Tag:**
   - **Role:** Provides a unique identity for each employee.
   - **Function:** Each employee is assigned a card or tag that can be scanned by the EM-18 reader.

4. **DS1307 Real-Time Clock (RTC):**
   - **Role:** Provides the current date and time.
   - **Function:** The LPC2129 communicates with the RTC through the I2C interface to obtain the date and time for a valid employee ID.

5. **Linux PC:**
   - **Role:** Handles attendance processing and storage.
   - **Function:** Receives the ID and time information from the controller through a serial USB-to-UART connection and processes the attendance record.

---

## 3. Software Part and Communication Overview

The software coordinates the RFID reader, LPC2129 microcontroller, RTC, and Linux PC. Each interface performs a specific task in the attendance process.

### A. RFID Data Reception — UART0

The EM-18 RFID reader sends the scanned card ID serially to the LPC2129. The microcontroller receives this information through its UART0 serial communication interface.

### B. Employee ID Verification

After receiving the RFID ID, the controller compares it with the authorized employee ID stored in the system.

- **Authorized ID:** The system accepts the employee ID and proceeds with attendance processing.
- **Unauthorized ID:** Access is denied, and the card is not recorded as a valid employee entry.

### C. Real-Time Clock — DS1307 and I2C

The DS1307 RTC maintains the current date and time. The LPC2129 communicates with the RTC using the I2C interface. For a valid employee ID, the controller reads the current date and time so that the attendance event can be recorded with its timestamp.

### D. PC Communication — Serial / USB-to-UART

The LPC2129 sends the employee ID and time information to the Linux PC through serial communication. The PC processes and stores the attendance information.

### E. Main System Operation

The overall program follows this sequence:

1. **Initialization:** The LPC2129 and the required communication interfaces are initialized.
2. **Card Scanning:** The EM-18 reader reads the employee's RFID card or tag.
3. **Data Reception:** The scanned ID is received by the LPC2129 through UART0.
4. **ID Verification:** The received ID is compared with the authorized employee ID.
5. **RTC Reading:** For a valid ID, the current date and time are read from the DS1307 RTC through I2C.
6. **PC Communication:** The ID and time information are sent to the Linux PC.
7. **Attendance Processing:** The Linux PC processes and stores the attendance information.

---

## 4. System Block Diagram

The system consists of four main blocks:

- **RFID Card / Tag:** Contains the unique employee ID.
- **EM-18 RFID Reader:** Reads the card ID and sends it to the controller.
- **LPC2129 ARM7:** Receives and verifies the ID and coordinates the system.
- **Linux PC:** Processes and stores the attendance information.

The **DS1307 RTC** provides date and time to the LPC2129 through I2C. **UART0** is used for serial communication involving the EM-18 reader, LPC2129, and Linux PC.

### Hardware / Interface Summary

| Component | Interface | Purpose |
|---|---|---|
| EM-18 RFID Reader | UART0 | Sends the scanned RFID tag ID |
| DS1307 RTC | I2C | Provides current date and time |
| LPC2129 | UART0 + I2C | Verifies IDs and coordinates the system |
| Linux PC | Serial (USB-to-UART) | Processes and stores attendance |

---

## 5. System Working — Step-by-Step Operation

1. **RFID Card / Tag:** Each employee is assigned a unique RFID card or tag.
2. **EM-18 RFID Reader:** When the employee scans the card, the reader reads its unique ID.
3. **LPC2129 — UART0:** The microcontroller receives the RFID data through UART0.
4. **ID Verification:** The received ID is compared with the authorized employee ID stored in the system.
5. **DS1307 RTC — I2C:** If the ID is valid, the controller reads the current date and time from the RTC.
6. **Linux PC:** The controller transmits the employee ID and time information to the Linux PC for attendance processing.

### System Decision

- **Authorized ID:** The access / attendance event is processed and recorded.
- **Unauthorized ID:** Access is denied and the ID is not recorded as a valid employee entry.

---

## 6. Future Scope

The current LPC2129-based prototype can be enhanced with the following features:

1. **Biometric Verification:** Add fingerprint or another biometric method along with RFID for stronger employee authentication.
2. **GSM / SMS Notifications:** Send instant notifications to administrators for access events or unusual activity.
3. **Wi-Fi and IoT Integration:** Connect the system to a Wi-Fi module and cloud platform for remote attendance monitoring.
4. **Database Integration:** Store employee details and attendance records in a database instead of flat files.
5. **Reports and Analytics:** Generate daily, weekly, and monthly attendance reports and summaries.

---

## 7. Technologies Used

- **Microcontroller:** ARM7 LPC2129
- **RFID Reader:** EM-18
- **RFID Medium:** RFID card / tag
- **Real-Time Clock:** DS1307 RTC
- **Serial Communication:** UART0
- **RTC Communication:** I2C
- **Computer Platform:** Linux PC
- **PC Connection:** USB-to-UART serial connection

---

**Project:** ARM Microcontroller-Based Secure RFID Employee Attendance and Access Management System  
**Organization:** Vector India Pvt. Ltd., Bangalore, Karnataka  
**Department:** Embedded Systems
