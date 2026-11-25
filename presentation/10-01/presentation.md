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

<!--@slide Usability and Accessibility-->

# Learning from an Existing Booking Service

### Competitor Analysis – Fresha

Six potential usability and accessibility issues
were identified through a screenshot-based audit.

| Finding | Improvement Direction |
| --- | --- |
| Incomplete service descriptions | Expandable information |
| Unclear final pricing | Transparent prices |
| Limited specialist information | Detailed profiles |
| Unexpected login requirement | Earlier notification |
| Low-contrast input borders | Stronger contrast |
| Unclear date availability | Distinct availability states |

### Key Takeaway

Clear information and accessible interface states
can reduce uncertainty during booking.

---

<!--@slide Mini Design System-->

# Consistent and Accessible Interface

### UI Guideline

- Role-based colors and consistent typography.
- Inter font with a clear visual hierarchy.
- Consistent spacing and component styling.
- Dark green for improved text and button contrast.

### Reusable Components

| Component | Variants |
| --- | --- |
| Button | Primary, Secondary, Disabled |
| Input field | Default, Focus, Filled, Error, Disabled |
| Time slot | Available, Selected, Unavailable |
| Specialist card | Reusable profile layout |

### Design Benefits

- Consistency across booking screens.
- Easier recognition of interface states.
- Reusable components for future development.

---

<!--@slide Mini Design System-->

# Consistent and Accessible Interface

### UI Guideline

- Role-based colors and consistent typography.
- Inter font with a clear visual hierarchy.
- Consistent spacing and component styling.
- Dark green for improved text and button contrast.

### Reusable Components

| Component | Variants |
| --- | --- |
| Button | Primary, Secondary, Disabled |
| Input field | Default, Focus, Filled, Error, Disabled |
| Time slot | Available, Selected, Unavailable |
| Specialist card | Reusable profile layout |

### Design Benefits

- Consistency across booking screens.
- Easier recognition of interface states.
- Reusable components for future development.

---

<!--@slide Final Prototype-->

# Interactive Booking Prototype

### Demonstration Scenario

A customer wants to book a manicure appointment
with a suitable specialist at a convenient time.

### Main Functions

- Compare services, prices and specialists.
- Select an available appointment.
- Enter contact information and review booking details.
- Complete the booking and receive confirmation.

### Success Criterion

The user reaches the confirmation screen
without assistance.

### Live Demonstration

[https://www.figma.com/proto/mPJRpHfxMoY9xdExhDQksj/Beauty-Salon-Booking?t=RPo1yX3yAxKMUYgv-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&node-id=4-3&starting-point-node-id=4%3A3](FIGMA_PROTOTYPE_LINK)

---

<!--@slide Takeaway-->

# Reflection and Future Development

### Current Limitations

- Small research sample of seven respondents.
- Limited usability testing and no completed retest.
- Simulated appointment availability and form validation.
- No real backend or payment integration.

### Self-Reflection

- The questionnaire provides initial evidence of user needs.
- Competitor analysis identifies improvement opportunities.
- Further testing is necessary to validate design decisions.

### Next Steps

- Conduct additional usability and accessibility tests.
- Measure task completion against the success criterion.
- Refine the interface based on observed user behavior.

### Final Takeaway

Good booking design reduces uncertainty and helps
customers make confident decisions.
