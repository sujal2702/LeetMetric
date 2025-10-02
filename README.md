# LeetMetric

A web application to track and visualize LeetCode problem-solving statistics for any user.

## Features

- Search for any LeetCode user by username
- Display problem-solving progress with visual progress circles
- Show statistics for Easy, Medium, and Hard problems
- Display overall submission counts
- Clean, responsive UI

## Important Setup Requirement

⚠️ **CORS Proxy Configuration Required**

This application uses the LeetCode GraphQL API, which requires a CORS proxy to work from a browser environment. Before using this application, you **must** enable the proxy service:

### Step 1: Enable CORS Anywhere Proxy

1. Visit: https://cors-anywhere.herokuapp.com/corsdemo
2. Click the "Request temporary access to the demo server" button
3. Wait for confirmation that temporary access has been granted

### Step 2: Verify Setup

The application uses the proxy URL: `https://cors-anywhere.herokuapp.com/`

If you encounter CORS errors, make sure you've completed Step 1 above.

## Usage

1. Open `index.html` in your web browser
2. Enter a valid LeetCode username in the search field
3. Click "Search" to fetch and display the user's statistics

## Username Requirements

- Must be 1-15 characters long
- Can contain letters (a-z, A-Z), numbers (0-9), hyphens (-), and underscores (_)
- Cannot be empty

## Files

- `index.html` - Main HTML structure
- `script.js` - JavaScript functionality and API calls
- `style1.css` - Styling and animations

## Technical Details

The application fetches data from LeetCode's GraphQL API endpoint:
- **API Endpoint**: `https://leetcode.com/graphql/`
- **Proxy**: `https://cors-anywhere.herokuapp.com/`
- **Method**: POST with GraphQL query

## Troubleshooting

**"Unable to fetch the User details" Error:**
- Ensure the CORS proxy is enabled (see Setup Requirement above)
- Check that the username exists on LeetCode
- Verify your internet connection

**"Invalid Username" Alert:**
- Check that the username meets the requirements listed above
- Remove any special characters except hyphens and underscores

## Note

This application is for educational purposes and uses a public CORS proxy service. For production use, consider implementing your own backend proxy server.
