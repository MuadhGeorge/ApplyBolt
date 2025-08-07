# ApplyBolt - One-Click Jobright Auto-Apply Tool

A production-ready Next.js 14 application for ApplyBolt, featuring auto-apply functionality for job applications with AI-powered tailoring and real-time analytics.

## Features

- 🚀 **One-Click Auto-Apply**: Chrome extension integration for Jobright
- 🤖 **AI-Powered Tailoring**: GPT-powered application customization
- 📊 **Real-Time Dashboard**: Usage analytics and application tracking
- 💳 **Stripe Integration**: Subscription billing and management
- 🔐 **Authentication**: Auth.js with Google and email sign-in
- 🌙 **Dark Mode**: Full dark/light theme support
- 📱 **Responsive Design**: Mobile-first responsive layout
- ♿ **Accessibility**: WCAG-AA compliant

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS + shadcn/ui
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Auth.js
- **Payments**: Stripe
- **Charts**: Recharts
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+ and pnpm
- Supabase account
- Stripe account
- Google OAuth credentials (optional)

### Installation

1. Clone the repository:
\`\`\`bash
git clone https://github.com/your-username/applybolt-website.git
cd applybolt-website
\`\`\`

2. Install dependencies:
\`\`\`bash
pnpm install
\`\`\`

3. Set up environment variables:
\`\`\`bash
cp .env.example .env.local
\`\`\`

Fill in your environment variables in `.env.local`.

4. Set up the database:
\`\`\`bash
# Run the SQL script in your Supabase dashboard
# or use the Supabase CLI
supabase db reset
\`\`\`

5. Run the development server:
\`\`\`bash
pnpm dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) to see the application.

## Project Structure

\`\`\`
├── app/                    # Next.js App Router pages
│   ├── api/               # API routes
│   ├── dashboard/         # Protected dashboard
│   ├── pricing/           # Pricing page
│   └── ...
├── components/            # React components
│   ├── ui/               # shadcn/ui components
│   └── ...
├── lib/                  # Utility functions
├── scripts/              # Database scripts
└── ...
\`\`\`

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SUPABASE_URL` | Supabase project URL | Yes |
| `SUPABASE_ANON_KEY` | Supabase anonymous key | Yes |
| `NEXTAUTH_SECRET` | NextAuth.js secret | Yes |
| `STRIPE_SECRET_KEY` | Stripe secret key | Yes |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret | Yes |
| `OWNER_EMAIL` | Owner email for unlimited access | No |

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

### Manual Deployment

\`\`\`bash
pnpm build
pnpm start
\`\`\`

## Database Schema

The application uses three main tables:

- `users`: User profiles and authentication
- `usage`: Application usage tracking
- `stripe_subscriptions`: Subscription management

See `scripts/create-tables.sql` for the complete schema.

## API Routes

- `GET /api/usage` - Get user usage statistics
- `POST /api/webhooks/stripe` - Handle Stripe webhooks

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, email support@applybolt.com or create an issue on GitHub.
