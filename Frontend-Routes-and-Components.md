# Organization of Frontend Components:

- `Root`
    - `App`

### **`/`** (Not logged in) 
- `NavHeader` 
    - `InterestLogo`
    - `NotLoggedInContent` (not really tied to this name)
        - `SocialLinks`
        - `Login`
        - `SignUp`
    - `SplashPage`
 
### **`/`** (Logged in)
- `NavHeader` 
    - `InterestLogo`
    - `LoggedInContent` (not really tied to this name)
        - `HomeButton`
        - `SearchBar`
        - `NotificationBell` 
        - `Messages` 
        - `UserProfile`
        - `UserDropdown`
            - `CurrentlyIn` link to **`/users/:userId`** 
            - Add Account link to **`/newAccount`**
            - Settings link to **`/settings`**
            - Log Out link to **`/`** (logged out)
- `PhotoFeed`
    - `Pins`
        - Social Pins (Pins that are always generated at the top of the feed that link to my linkdin, Github, and personal site)
        - Randomly generated pins
 
- `CreatePin` (Floating button) link to **/newPin**
- `Help` (floating button) link to **/help** (this will contain info about this project)

### **`/:userId/saved`** (Logged in)

- `NavHeader` 
    - InterestLogo
    - `LoggedInContent` (not really tied to this name)
- `UserInfo`
    - `ProfilePhoto`  
    - UserFullNameDisplay 
    - `UsernameDisplay` 
    - `FollowingFollowers`
    - `ShareBtn`  
    - `EditProfileBtn` link to **`/settings`**
- `SortBoardsDropdown`
    - A to Z
    - Last Saved To
- `Create`
    - Pin link to **/newPin**
    - Board (no link just modulo render)
- `AllBoardsContainer`
    - `AllPins`
    - `BoardDisplay` link to **`/:userId/:board-name`**

### **`/:userId/settings`** (Logged in)

- `NavHeader` 
    - InterestLogo
    - `LoggedInContent` (not really tied to this name)
- `SettingsSidebar`
    - `PublicProfile`
        -`EditProfileForm`
    - Account settings
        -`EditAccountForm`
    - Notifications (Link to notifications if I get there, this is a bonus feature)

### **`/pin-builder`** (Logged in)
- `NavHeader` 
    - InterestLogo
    - `LoggedInContent` (not really tied to this name)
- `CreatePinContainer`
    - `BoardSelectorDropdown`
    - `DDPhoto`
    - `PinText`

### `Modals`
- `Login`
- `SignUp`
- `CreateBoard`



