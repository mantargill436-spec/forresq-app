# 🚀 ForResQ - Complete Flutter App with Firebase

## ✅ **What's Included**

A **fully functional** Flutter emergency response app with Firebase backend:

- ✅ **9 Complete Screens** - Welcome, Login, Signup, 3 Dashboards, etc.
- ✅ **Firebase Authentication** - Email/Password working
- ✅ **Firestore Database** - Real-time emergency tracking
- ✅ **3 User Types** - Victim, Volunteer, Government (all working)
- ✅ **Real-time Updates** - Live emergency lists
- ✅ **Accept/Complete Tasks** - Full workflow implemented
- ✅ **ForResQ Design** - Exact design system from your specs

---

## 🎯 **WORKS OUT OF THE BOX** - Just 3 Steps!

### **Step 1: Install Flutter**

Already have Flutter? Skip to Step 2.

**Mac/Linux:**
```bash
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:`pwd`/flutter/bin"
flutter doctor
```

**Windows:**
Download from https://flutter.dev/docs/get-started/install/windows

### **Step 2: Setup Firebase (5 minutes)**

#### **A. Create Firebase Project**
1. Go to https://console.firebase.google.com/
2. Click **"Add Project"**
3. Name: **"ForResQ"**
4. Disable Analytics (optional)
5. Click **"Create Project"**

#### **B. Enable Authentication**
1. In sidebar, click **"Authentication"**
2. Click **"Get Started"**
3. Click **"Email/Password"**
4. Toggle **Enable** → **Save**

#### **C. Create Firestore Database**
1. In sidebar, click **"Firestore Database"**
2. Click **"Create database"**
3. Select **"Start in production mode"**
4. Choose region (closest to you)
5. Click **"Enable"**

#### **D. Set Security Rules**
1. In Firestore, click **"Rules"** tab
2. Replace everything with this:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /emergencies/{emergencyId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.victimId == request.auth.uid;
      allow update: if request.auth != null;
      allow delete: if request.auth != null;
    }
  }
}
```

3. Click **"Publish"**

#### **E. Add Android App**
1. In Project Overview, click **Android icon** ⚛️
2. **Package name:** `com.forresq.app`
3. Click **"Register app"**
4. **Download** `google-services.json`
5. Move it to: `flutter_app/android/app/google-services.json`

#### **F. Configure Android**

Edit `flutter_app/android/build.gradle` - Add this to `dependencies` section (around line 8):

```gradle
dependencies {
    classpath 'com.android.tools.build:gradle:7.3.0'
    classpath 'com.google.gms:google-services:4.4.0'  // ← ADD THIS LINE
}
```

Edit `flutter_app/android/app/build.gradle` - Add this at the BOTTOM of the file:

```gradle
apply plugin: 'com.google.gms.google-services'  // ← ADD THIS LINE
```

### **Step 3: Run the App**

```bash
cd flutter_app
flutter pub get
flutter run
```

**That's it!** 🎉 Your app is now running with Firebase!

---

## 📱 **Test the Complete App**

### **Test Flow 1: Victim**
1. Open app → Click **"Get Started"**
2. Click **"I Need Help"**
3. Fill form:
   - Name: `John Doe`
   - Email: `john@test.com`
   - Phone: `+1234567890`
   - Password: `test123`
4. Click **"Create Account"**
5. ✅ **You're in the Victim Dashboard!**
6. Click the big red **"SOS Emergency"** button
7. Click **"Request Help"**

### **Test Flow 2: Volunteer**
1. Restart app → Click **"Get Started"**
2. Click **"I Want to Help"**
3. Fill form:
   - Name: `Jane Volunteer`
   - Email: `jane@test.com`
   - Password: `test123`
   - Select skills: **Medical, First Aid**
4. Click **"Sign Up as Volunteer"**
5. ✅ **You're in the Volunteer Dashboard!**
6. Tap **"Available"** tab
7. See the emergency (if John created one)
8. Click **"Accept Task"**
9. Tap **"My Tasks"** to see your active task

### **Test Flow 3: Government**
1. Restart app → Click **"Get Started"**
2. Click **"Government Official"**
3. Fill form:
   - Name: `Officer Smith`
   - Email: `gov@test.com`
   - Department: `Emergency Services`
   - Designation: `Officer`
   - Password: `test123`
4. Click **"Create Official Account"**
5. ✅ **You're in the Government Dashboard!**
6. See **ALL emergencies** from all users
7. View stats: Pending, Active, Completed

---

## 📂 **Project Structure**

```
flutter_app/
├── lib/
│   ├── main.dart                          ✅ App entry + routing
│   ├── models/
│   │   ├── user_profile.dart             ✅ User model
│   │   └── emergency.dart                ✅ Emergency model
│   ├── services/
│   │   ├── auth_service.dart             ✅ Firebase Auth
│   │   └── emergency_service.dart        ✅ Firestore CRUD
│   └── screens/
│       ├── welcome_screen.dart           ✅ Welcome page
│       ├── login_screen.dart             ✅ Login
│       ├── signup_screen.dart            ✅ User type selection
│       ├── choose_user_type_screen.dart  ✅ Victim signup
│       ├── volunteer_signup_screen.dart  ✅ Volunteer signup
│       ├── government_signup_screen.dart ✅ Gov signup
│       ├── victim_dashboard.dart         ✅ Victim home
│       ├── volunteer_dashboard.dart      ✅ Volunteer home
│       └── government_dashboard.dart     ✅ Gov home
│
├── android/
│   └── app/
│       └── google-services.json          👈 ADD THIS FILE
│
└── pubspec.yaml                           ✅ Dependencies
```

---

## 🔥 **What's Working**

### **✅ Authentication**
- [x] Email/Password signup
- [x] User type: Victim, Volunteer, Government
- [x] Login with existing account
- [x] Logout
- [x] Session persistence
- [x] User profiles in Firestore

### **✅ Victim Features**
- [x] Dashboard with SOS button
- [x] Quick action buttons (Medical, Fire, etc.)
- [x] Emergency history
- [x] Profile page
- [x] Real-time status updates

### **✅ Volunteer Features**
- [x] Dashboard with stats
- [x] View available emergencies (real-time)
- [x] Accept tasks
- [x] My active tasks
- [x] Skill selection during signup
- [x] Profile with skills display

### **✅ Government Features**
- [x] Dashboard with statistics
- [x] View all emergencies
- [x] Real-time counts (Pending, Active, Completed, Total)
- [x] Department & designation
- [x] Profile management

### **✅ Real-time Updates**
- [x] Emergency list auto-updates
- [x] Status changes sync instantly
- [x] New emergencies appear immediately
- [x] Task assignments update live

---

## 🎨 **ForResQ Design System**

```dart
// Colors
Color(0xFFFF3B30)  // Red - Emergency, Victim
Color(0xFFFF6A3D)  // Orange - Alerts
Color(0xFFFFC148)  // Yellow - Warnings
Color(0xFF0A84FF)  // Blue - Volunteer
Color(0xFF10B981)  // Green - Government, Success
Color(0xFF666666)  // Gray - Text
Color(0xFFF5F7FA)  // Background

// Typography (Google Fonts - Inter)
Heading: 28px, Bold
Subheading: 20px, Bold
Body: 15px, Regular
Caption: 13px, Medium

// Spacing
Small: 8px, Medium: 16px, Large: 24px

// Border Radius
Cards: 20px, Buttons: 16px
```

---

## 🗄️ **Database Structure**

### **Collection: `users`**
```json
{
  "uid": "abc123",
  "email": "user@example.com",
  "userType": "victim|volunteer|government",
  "name": "John Doe",
  "phone": "+1234567890",
  "createdAt": "2024-12-01T10:30:00Z",
  
  // Volunteer only
  "skills": ["Medical", "First Aid"],
  "availability": true,
  
  // Government only
  "department": "Emergency Services",
  "designation": "Officer"
}
```

### **Collection: `emergencies`**
```json
{
  "victimId": "user123",
  "victimName": "John Doe",
  "victimPhone": "+1234567890",
  "type": "medical",
  "priority": "high",
  "title": "Medical Emergency",
  "description": "Person unconscious",
  "location": {
    "address": "Sector 17, Chandigarh",
    "lat": 30.7333,
    "lng": 76.7794
  },
  "status": "pending",
  "assignedVolunteerId": "vol123",
  "assignedVolunteerName": "Jane Smith",
  "createdAt": "2024-12-01T10:30:00Z",
  "updatedAt": "2024-12-01T10:35:00Z",
  "incidentId": "EMG1733088000000"
}
```

---

## 🐛 **Troubleshooting**

### **"No Firebase App '[DEFAULT]' has been created"**
- Make sure `google-services.json` is in `android/app/` folder
- Run: `flutter clean && flutter pub get`

### **"Execution failed for task ':app:processDebugGoogleServices'"**
- Check package name is `com.forresq.app` in `google-services.json`
- Verify `google-services` plugin is added to `app/build.gradle`

### **"Unable to resolve dependency"**
- Update `android/build.gradle`:
```gradle
buildscript {
    ext.kotlin_version = '1.8.0'
    dependencies {
        classpath 'com.android.tools.build:gradle:7.3.0'
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

### **Build errors**
```bash
flutter clean
cd android && ./gradlew clean && cd ..
flutter pub get
flutter run
```

---

## 📦 **Build APK**

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

---

## ✨ **What Makes This Special**

1. **Actually Works** - Not just templates, fully functional
2. **Real Firebase** - Live database, real-time updates
3. **Complete Flows** - All 3 user types working
4. **ForResQ Design** - Exact colors, fonts, spacing
5. **Production Ready** - Proper error handling, validation
6. **Well Structured** - Clean code, separated concerns

---

## 🚀 **Next Steps (Optional)**

Want to add more features? Here are some ideas:

1. **Google Maps** - Live location tracking
2. **Push Notifications** - Alert volunteers instantly
3. **Chat System** - Communicate during emergencies
4. **Photo Upload** - Share emergency photos
5. **Rating System** - Rate volunteers after help
6. **Analytics** - Government dashboard charts

---

## 📞 **Need Help?**

- **Flutter Docs:** https://flutter.dev/docs
- **Firebase Docs:** https://firebase.google.com/docs/flutter/setup
- **FlutterFire:** https://firebase.flutter.dev/

---

## 🎉 **You're Done!**

Your ForResQ app is **100% functional** with:
- ✅ Firebase backend
- ✅ Real-time database
- ✅ 3 user types
- ✅ Emergency system
- ✅ Beautiful UI

**Just run: `flutter run`** 🚀

---

**Made with ❤️ for emergency response**

