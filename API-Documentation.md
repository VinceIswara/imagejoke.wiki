# API Documentation

## Supabase Integration

### Authentication

javascript
// Initialize authentication
const { data: { session }, error } = await supabase.auth.getSession()
// Sign in with Google
const { error } = await supabase.auth.signInWithOAuth({
provider: 'google',
options: {
redirectTo: process.env.REACT_APP_BASE_URL
}
})
// Sign out
const { error } = await supabase.auth.signOut()


### Storage Operations

javascript
// Upload image
const { data, error } = await supabase.storage
.from('images')
.upload(${userId}/${fileName}, file)
// Get image URL
const { data } = supabase.storage
.from('images')
.getPublicUrl(${userId}/${fileName})
// List user's images
const { data, error } = await supabase.storage
.from('images')
.list(userId)



## Environment Variables
Required environment variables for the application:

| Variable | Description | Example |
|----------|-------------|---------|
| REACT_APP_SUPABASE_URL | Supabase project URL | https://your-project.supabase.co |
| REACT_APP_SUPABASE_ANON_KEY | Supabase anonymous key | eyJ0eXAiOiJKV1QiLC... |
| REACT_APP_BASE_URL | Application base URL | http://localhost:3000 |

