
# WitsQuest Help & Documentation

This page provides instructions on how to use the WitsQuest site.  

To avoid overwhelming users with too much documentation, detailed guides are hosted on **Notion**. Users can access these guides via links located at the **bottom of the Help section** in the application.

- [[Full User Guide](https://pattern-zircon-799.notion.site/WitsQuest-User-Guide-290fdf0881da803b8754c702078ae9e4?source=copy_link)](#user-guide)
- [[Full Admin Guide](https://pattern-zircon-799.notion.site/WitsQuest-Admin-Guide-290fdf0881da80ae9e9cf3dcad96b71c?source=copy_link)](#admin-guide)

---

# User Guide

## Getting Started

1. **Sign up** or **log in** using your email and password, or continue with Google.
2. After logging in, you'll be directed to the **Home** page displaying your dashboard.
3. Initially, your dashboard will have no quests, badges, or hunts — but that will change as you start exploring.

---

## Adding Quests to Your Dashboard

1. Navigate to the **Quests** page using the navigation bar.
2. Browse through the available quests.
3. Click **View Details** to see:
   - The badge you can earn
   - The quest location
   - A map showing the quest area
4. Click **Add to My Quests** to include it on your dashboard.

**Alternative Method:**
1. Select **Map** on the Quests page to view all nearby location quests.
2. Click any map pin to open a popup with quest details.
3. From the popup, click **Add to My Quests** to save it.

---

## Playing Quests

1. Go to the **Home** page using the navigation bar.
2. Under **Ongoing Quests**, click **View** next to the quest you want to start.

### Quest Details

The Quest Details page displays:
- The number of points you can earn
- The location name
- A live map showing:
  - Your location (blue marker)
  - The quest target (red pin)
  - The completion area (blue circle)

**Completing the Quest:**
- If you are outside the quest radius, the **Check-in & Complete** button is disabled.
- Once inside the radius, the button activates.
- Some quests require answering a quiz question correctly to complete.
- When you're in range and answer correctly, click **Check-in & Complete** to finish.

**Map Controls:**
- If you move the map too far, press **Center on Me** to refocus on your location.

### On Completion

- Points are added to your total.
- You unlock a new badge.
- You can return to the **Home** page anytime to view completed quests and earned badges.

---

## Hunts

Hunts are timed, surprise challenges that appear during certain quests.

1. When a hunt starts, you'll receive a notification.
2. Click **View** to open the hunt.
3. Answer the question correctly within the time limit to earn points and a special badge.

---

## Private Leaderboards

1. Go to the **Leaderboard** page.
2. Change the dropdown from **Public** to **Private**.

### Creating a New Private Leaderboard

1. Click **Create**.
2. Enter a name for your new leaderboard.
3. Click **Create** again.
   - A new leaderboard will appear with only you as the initial player.
4. Click **Show Code**, then **Copy** to get your leaderboard's unique code.
5. Share this code with friends so they can join.
6. Once they join, their points will appear automatically.
7. Click **Back** to return to your leaderboard list.

### Joining an Existing Private Leaderboard

1. Click **Join**.
2. Enter the code shared by a friend.
3. Click **Join** again to confirm.
4. You are now part of that leaderboard.

---

# Admin Guide

## Overview

The Admin Dashboard allows you to create and manage all content in WitsQuest.

- **ADD Pages**: Create new items (quests, locations, collectibles, hunts, quizzes)
- **MANAGE Pages**: Edit or delete existing items

---

## Quick Workflow

### Initial Setup Order

1. Create Locations (needed for location-based quests)
2. Create Collectibles (badges/rewards)
3. Create Hunts (quest collections)
4. Create Quizzes (for quiz-based quests)
5. Create Quests (link to locations, collectibles, hunts, quizzes)

### Regular Maintenance

- **Update**: Go to Manage → Click Edit → Make changes → Save
- **Delete**: Go to Manage → Click Delete → Confirm
- **Refresh**: Click Refresh button to reload latest data

---

## Creating Content

### Creating Quests

1. Navigate to Admin Dashboard → **"Create Quest"**

**Required Fields:**
- **Quest Name**: Descriptive name (e.g., "Find the Hidden Treasure")
- **Quest Description**: Instructions and context for users

**Optional Fields:**
- **Collectible**: Badge/reward for completion
- **Location**: Physical location for the quest
- **Hunt**: Link to a hunt collection
- **Quiz**: Quiz users must complete
- **Points Achievable**: Points earned (default: 0)
- **Active**: Toggle to show/hide quest

**Basic Quest Example:**
1. Enter Quest Name
2. Enter Quest Description
3. Check Active checkbox
4. Click "Create Quest"

**Quest with Rewards Example:**
1. Enter Quest Name and Description
2. Select a Collectible
3. Enter Points Achievable
4. Check Active checkbox
5. Click "Create Quest"

---

### Creating Locations

1. Navigate to Admin Dashboard → **"Create Location"**

**Required Fields:**
- **Drop a Pin on Map**: Click on map to set coordinates (auto-populates Latitude & Longitude)
- **Location Name**: Descriptive name (e.g., "Downtown Park")
- **Radius**: Completion radius in meters (must be positive)

**Notes:**
- Latitude & Longitude are read-only (auto-populated from map)
- Adjust pin by clicking map multiple times
- Latitude/Longitude show 6 decimal places

**Creating a Basic Location:**
1. Click on map to drop pin
2. Enter Location Name
3. Enter Radius (e.g., 100)
4. Click "Create Location"

---

### Creating Collectibles

1. Navigate to Admin Dashboard → **"Create Collectible"**

**Required Fields:**
- **Collectible Name**: Badge name (e.g., "Explorer Badge")

**Optional Fields:**
- **Description**: What the collectible represents
- **Upload Image**: Badge image (PNG, JPG, GIF)
  - Recommended: Square images (300x300px or larger)
  - File size: Under 5MB

**Basic Collectible Example:**
1. Enter Collectible Name
2. Click "Create Collectible"

**Collectible with Image Example:**
1. Enter Collectible Name
2. Click "Upload Image" and select file
3. Wait for upload to complete
4. Verify image preview
5. Click "Create Collectible"

---

### Creating Hunts

1. Navigate to Admin Dashboard → **"Create Hunt"**

**Required Fields:**
- **Hunt Name**: Descriptive name (e.g., "Downtown Explorer Hunt")
- **Question**: Question users answer (e.g., "What year was this built?")
- **Answer**: Correct answer (case-sensitive)

**Optional Fields:**
- **Description**: Explains hunt theme
- **Time Limit**: Minutes for completion
- **Collectible**: Badge/reward
- **Points Achievable**: Points earned

**Basic Hunt Example:**
1. Enter Hunt Name
2. Enter Question
3. Enter Answer
4. Click "Create Hunt"

**Hunt with Rewards Example:**
1. Enter Hunt Name
2. Enter Question
3. Enter Answer
4. Select a Collectible
5. Enter Points Achievable
6. Click "Create Hunt"

---

### Creating Quizzes

1. Navigate to Admin Dashboard → **"Create Quiz"**

**Required Fields:**
- **Question Text**: The quiz question (e.g., "What is the capital of France?")
- **Question Type**: "Text / Short Answer" or "Multiple Choice"
- **Correct Answer**: The correct answer

**For Multiple Choice Only:**
- **Options**: At least 2 options required
- Click "Add Option" to add more
- Click delete button to remove options

**Text / Short Answer Quiz Example:**
1. Enter Question Text
2. Select "Text / Short Answer"
3. Enter Correct Answer
4. Click "Create Quiz"

**Multiple Choice Quiz Example:**
1. Enter Question Text
2. Select "Multiple Choice"
3. Enter at least 2 Options
4. Select Correct Answer from dropdown
5. Click "Create Quiz"

---

## Managing Content

### Managing Quests

1. Navigate to Admin Dashboard → **"Manage Quests"**

**Edit Quest:**
1. Click "Edit" button next to quest
2. Update any fields
3. Click "Save Quest"

**Delete Quest:**
1. Click "Delete" button next to quest
2. Confirm deletion
3. Quest is permanently removed

**Other Actions:**
- **Refresh**: Click "Refresh" to reload quests
- **Create New**: Click "New Quest" to create another

---

### Managing Locations

1. Navigate to Admin Dashboard → **"Manage Locations"**

**Edit Location:**
1. Click "Edit" button next to location
2. Update Name, Coordinates, or Radius
3. Click on map to adjust coordinates if needed
4. Click "Save Location"

**Delete Location:**
1. Click "Delete" button next to location
2. Confirm deletion
3. Location is permanently removed

**Other Actions:**
- **Refresh**: Click "Refresh" to reload locations
- **Create New**: Click "New Location" to create another

---

### Managing Collectibles

1. Navigate to Admin Dashboard → **"Manage Collectibles"**

**Edit Collectible:**
1. Click "Edit" button next to collectible
2. Update Name, Description, or Upload Image
3. Click "Save Badge"

**Delete Collectible:**
1. Click "Delete" button next to collectible
2. Confirm deletion
3. Collectible is permanently removed

**Other Actions:**
- **Refresh**: Click "Refresh" to reload collectibles
- **Create New**: Click "New Badge" to create another

---

### Managing Hunts

1. Navigate to Admin Dashboard → **"Manage Hunts"**

**Edit Hunt:**
1. Click "Edit" button next to hunt
2. Update Name, Description, Question, Answer, Time Limit, Collectible, or Points
3. Click "Save Hunt"

**Delete Hunt:**
1. Click "Delete" button next to hunt
2. Confirm deletion
3. Hunt is permanently removed

**Other Actions:**
- **Refresh**: Click "Refresh" to reload hunts
- **Create New**: Click "New Hunt" to create another

---

### Managing Quizzes

1. Navigate to Admin Dashboard → **"Manage Quizzes"**

**Edit Quiz:**
1. Click "Edit" button next to quiz
2. Update Question Text, Type, Options, or Correct Answer
3. Click "Save Quiz"

**Delete Quiz:**
1. Click "Delete" button next to quiz
2. Confirm deletion
3. Quiz is permanently removed

**Other Actions:**
- **Refresh**: Click "Refresh" to reload quizzes
- **Create New**: Click "New Quiz" to create another

---

### Managing Admin Privileges

1. Navigate to Admin Dashboard → **"Manage Admins"**

**Make Admin:**
1. Find the user in the list
2. Click "Make Admin"
3. User now has admin privileges

**Remove Admin:**
1. Find the admin in the list
2. Click "Remove Admin"
3. User is downgraded to regular user

**Other Actions:**
- **Refresh**: Click "Refresh" to reload user data

---

## Helpful Tips

**For Users:**
- Use the map often — it's your best guide for navigation
- Quests with quizzes offer bonus points
- Completing more quests unlocks new badges and rewards
- Create or join private leaderboards for friendly competition

**For Admins:**
- Always create Locations before Quests that use them
- Always create Collectibles before Quests that award them
- Use meaningful names and descriptions for all content
- Test quests by playing them before releasing to users
- Use the Refresh button to ensure you have the latest data