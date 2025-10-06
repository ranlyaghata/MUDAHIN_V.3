# MudahIn - Hybrid Ticketing Platform

Platform ticketing hybrid dengan AI WhatsApp sebagai intelligent assistant untuk discovery & initiation.

## 🚀 Features

- **AI WhatsApp Integration** - Booking via WhatsApp dengan AI assistant
- **Dual Payment** - QRIS & Manual Transfer dengan Moota.co
- **Dynamic Forms** - Customizable attendee data collection
- **Multi-Role System** - Buyer, Seller, Affiliate, Admin
- **E-Ticket dengan Flyer** - Professional ticket design

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS, shadcn/ui
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL, Redis
- **Payment**: Xendit (QRIS), Moota.co (Bank Transfer)
- **Messaging**: WhatsApp Business API, Resend (Email)

## 📁 Project Structuremudahin/
├── app/ # Next.js App Router
├── components/ # React components
├── lib/ # Utilities & configurations
├── prisma/ # Database schema & migrations
└── public/ # Static assets


## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Setup database
npx prisma generate
npx prisma db push

# Run development server
npm run dev
 
