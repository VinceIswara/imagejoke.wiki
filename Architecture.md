# Architecture

## Project Structure

src/
├── components/
│ ├── Auth/ # Authentication components
│ ├── ImageUploader/ # Image upload and processing
│ └── SignOutButton/ # Sign out functionality
├── styles/
│ └── variables.css # Global CSS variables
├── App.js # Main application component
└── supabaseClient.js # Supabase configuration


## Key Components

### Auth Component
- Handles Google OAuth authentication
- Manages user session
- Handles sign-in redirects

### ImageUploader Component
- Manages image upload to Supabase storage
- Handles file validation
- Displays upload history
- Processes images for caption generation

### SignOutButton Component
- Manages sign-out process
- Handles proper redirects
- Maintains session state

## State Management
- Uses React useState for local state
- Supabase real-time subscriptions for auth state
- Local storage for persistent data

## Styling Approach
- Mobile-first responsive design
- CSS modules for component-specific styles
- Global variables for consistent theming