<!--@slide Opening-->

# Beauty Salon Booking

### User-Centered Design of an Online Appointment Booking System

**UX Ergonomics – Individual Semester Project**

**Author:** Sodbayar Munkhsaikhan

**Neptun:** KO4NHK

**University of Pécs**

---

<!--@slide Problem and Motivation-->

# Why Improve Beauty Salon Booking?

### Problem

- Difficulty comparing specialists and their experience.
- Unclear pricing and appointment availability.
- Uncertainty when making booking decisions.

### Target Users

Customers who want to book beauty salon appointments online.

### Project Goal

Create a clear, efficient and accessible booking experience
that supports confident decision-making.

---

<!--@slide User Research-->

# Understanding Customer Needs

### Research Method

- Online questionnaire with 7 respondents.
- Analysis of customer needs and booking difficulties.
- Affinity mapping to organize research responses.

### Main Areas of Investigation

- Transparent service and pricing information.
- Specialist experience and customer ratings.
- Convenient appointment selection.

### Design Implication

Prioritize clear information and simple decision-making
throughout the booking process.

---

<!--@slide Persona and User Journey-->

# Understanding the User Journey

### Target Persona

- Customer looking for a suitable beauty salon appointment.
- Values clear pricing, specialist information and flexibility.
- Wants to avoid uncertainty and unnecessary booking steps.

### Main User Journey

```mermaid
flowchart LR
    A[Choose service] --> B[Compare specialists]
    B --> C[Select time]
    C --> D[Enter details]
    D --> E[Confirmation]
```

### Main Pain Points

- Difficulty comparing specialists.
- Uncertainty about available appointments.
- Potential confusion during booking confirmation.

---

<!--@slide Solution Direction-->

# From Problems to Design Solutions

| Identified Problem | Design Decision |
| --- | --- |
| Difficult specialist comparison | Profiles with experience, ratings and portfolios |
| Unclear pricing | Visible service prices and booking summary |
| Uncertain availability | Available, selected and unavailable time slots |
| Booking complexity | Step-by-step booking process |
| Input errors | Clear validation messages |

### Selected Solution

A mobile-first booking interface that reduces uncertainty
and supports informed customer decisions.

### Project Scope

Focus on the manicure booking process rather than
developing a complete salon management system.

---

<!--@slide Information Architecture-->

# Structure of the Booking Process

### Information Architecture

- Services: descriptions, prices and duration.
- Specialists: experience, ratings and portfolios.
- Appointments: dates and available time slots.
- Booking: contact details, summary and confirmation.

### User Flow

```mermaid
flowchart LR
    A[Select service] --> B[Select specialist]
    B --> C[Choose time]
    C --> D[Booking details]
    D --> E[Confirmation]
    C --> F[No available times]
    D --> G[Invalid email]
```

### Exceptional States

Unavailable appointments and invalid input are handled
through dedicated interface states.

---
