Ticketing App 🎟️📱

A modern, intuitive event and travel ticketing application built with SwiftUI to browse events, select seats or passes, and manage digital tickets seamlessly on iOS.

📱 About The Project

Ticketing App is an iOS mobile application designed to streamline the ticket discovery, booking, and pass-management experience. Built with SwiftUI, the app provides a clean, responsive user interface where users can explore upcoming events or transit options, customize ticket quantities and tiers, and view digital boarding passes or QR-coded tickets in one place.

This project demonstrates core iOS app architecture principles, including multi-screen navigation (NavigationStack), state-driven seat/ticket selection, dynamic price calculation, custom card UI components, and persistent booking history.

🛠️ Built With

SwiftUI — Declarative UI framework used for building interactive event feeds, booking forms, and custom ticket pass cards.

Swift — Core business logic, booking state management, pricing calculations, and data modeling.

Xcode / iOS SDK — Development, SwiftUI Previews, and iOS Simulator testing environment.

✨ Features

Event & Destination Discovery: Browse upcoming events, shows, or transit routes with rich visual cards, dates, venues, and starting prices.

Interactive Ticket & Tier Selection: Choose ticket categories (e.g., General Admission, VIP, Standard, Express), adjust quantities, and view real-time total cost breakdowns.

Streamlined Checkout Flow: Enter attendee details and confirm bookings with instant validation and order summary previews.

Digital Ticket Wallet: Access booked tickets anytime via dedicated pass views featuring event metadata, booking reference IDs, and scannable pass layouts.

Responsive Native Design: Crafted with adaptive SwiftUI layouts, smooth transitions, and support for both Light and Dark Mode.


📂 Project Structure

Ticketing-app/
├── TicketingApp.swift      # App entry point and root navigation setup
├── Models/                 # Data models for Events, Tickets, and Bookings
├── Views/
│   ├── ContentView.swift   # Main discovery feed and tab navigation
│   ├── DetailView.swift    # Event/route details and ticket tier selection
│   ├── CheckoutView.swift  # Attendee info and order confirmation flow
│   └── MyTicketsView.swift # Digital wallet displaying booked passes
└── Assets.xcassets         # App icons, banners, and custom theme colors

Distributed under the MIT License. See LICENSE for more information.
