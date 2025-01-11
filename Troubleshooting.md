# Troubleshooting Guide

## Common Issues

### Authentication Issues

#### 401 Unauthorized Error
**Problem**: Getting 401 errors when trying to authenticate
**Solution**:
1. Verify Supabase anon key is correct
2. Check if environment variables are properly loaded
3. Clear browser cache and local storage
4. Ensure redirect URLs match in Supabase dashboard

#### Sign Out Not Working
**Problem**: Sign out button doesn't redirect properly
**Solution**:
1. Verify BASE_URL environment variable
2. Check if using correct URL for environment
3. Clear session storage

### Image Upload Issues

#### Upload Fails
**Problem**: Images fail to upload
**Solution**:
1. Check file size (max 2MB)
2. Verify storage bucket permissions
3. Ensure user is authenticated
4. Check network connection

### Development Issues

#### Local Development
**Problem**: Changes not reflecting in development
**Solution**:
1. Clear npm cache: `npm cache clean --force`
2. Delete node_modules: `rm -rf node_modules`
3. Reinstall dependencies: `npm install`
4. Restart development server

#### Deployment Issues
**Problem**: GitHub Pages deployment fails
**Solution**:
1. Verify GitHub Pages is enabled
2. Check if gh-pages branch exists
3. Ensure homepage in package.json is correct
4. Run `npm run deploy` with clean working directory