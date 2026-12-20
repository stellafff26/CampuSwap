# Campus Second-Hand Market

A modern campus second-hand marketplace mobile application built with Flutter and Firebase, designed for university students to buy and sell items safely within their own campus community.

## Core Features

### Authentication
- Firebase Email & Password Authentication
- University selection during registration
- User profile data stored in Firebase


### Homepage & Product browsing
- Browse all available listings
- Filter products by:
  - Category
  - University
- Keyword-based product search
- Product category icons synchronized with Insights dashboard


### Product Detail
- View:
  - Product image
  - Price
  - Description
  - University
  - Category
- Buy Now purchase flow
- Sold products are automatically disabled and displayed as: `Item Sold Out`


### Upload Product
Users can upload products with:
- Product image
- Product name
- Description
- Price
- Category

University information is automatically filled from the user profile.


### AI Features (Gemini API - gemini-2.5-flash)

#### AI Auto-fill
After uploading a product image, users can tap: `Auto-fill with AI`

The AI automatically generates:
- Product title
- Description
- Category


#### AI Smart Reply
Inside chat rooms, users can generate instant reply suggestions.

The AI:
- Reads recent chat history as context
- Identifies whether the user is a buyer or seller
- Generates concise and natural responses
- Adapts replies for campus marketplace conversations
  - meetup location suggestions
  - time arrangement
  - confirmation replies

### Data Visualization Dashboard

Insights dashboard includes:
- Total product listings
- Product distribution by category
- Matching category visualization icons


### Real-time Messaging

#### Product-based Chat
- Buyers and sellers can communicate directly for a specific item
- Each chat room is linked to its corresponding product


#### Chat Features
- Real-time messaging
- Message timestamps
- Opponent username display
- Direct product navigation from chat header

Users can tap the product card at the top of the chat room to instantly return to the Product Detail page.


### Notification (Inbox)
- Centralized conversation management
- Stores all historical buyer & seller chats
- Easy access to previous conversations
- A red dot appears when a new message is received and disappears once the message is read
- Bottom navigation bar Inbox icon displays a numbered unread message badge 
- Chats with unread messages are highlighted with a red dot and bolded text inside the Inbox list
- Opening a chat automatically marks messages as read and instantly updates unread counters


### Profile Page
Users can:
- View account information
- Manage uploaded products
- View favourites
- Access bought items
- Access sold items
- View dashboard analytics


### Favourites
- Save products using ❤️ button
- Remove saved products anytime
- Direct navigation to latest Product Detail page


### Bought Items Integration
Added dedicated Bought button support.

After purchasing a sold item:
- The system automatically retrieves buyer/seller IDs
- Users are redirected to a dedicated OrderChatScreen
- Simplifies post-purchase communication

### Sold Items Integration
Added dedicated Sold button support.

After an item is sold:
- Sellers can directly access the dedicated OrderChatScreen
- The system automatically retrieves the corresponding buyer information
- Simplifies after-sale communication and meetup arrangement


### Public User Profile

Users can tap another person's username inside chat rooms to access their public profile.

The public profile displays:
- User's name and university
- All products currently listed by that user


### Payment Workflow

```text
Buy Now → Confirm Payment → Payment Successful → Order Chat
```


### App Flow

```text
Register
   ↓
Login
   ↓
Homepage
   ├── Browse Products
   ├── Search / Filter
   └── Upload Product
            ↓
      Product Detail
            ↓
         Buy Now
            ↓
          Payment
            ↓
   Payment Successful
            ↓
   Real-time Order Chat

Profile Page
├── My Listings
├── Favourites
├── Bought Items
├── Inbox
└── Insights Dashboard

Chat System
├── Product Navigation
├── AI Smart Reply
└── Public User Profile
```


## Tech Stack

### Frontend
- Flutter

### Backend & Services
- Firebase Authentication
- Cloud Firestore
- Firebase Storage

### AI Integration
- Gemini API (`gemini-2.5-flash`)


## Setup Guide

### Prerequisites
- Flutter SDK installed 
- VS Code Flutter & Dart extensions installed
- Android Studio installed with Android emulator 

### Create the Flutter project
Open PowerShell in the folder where you want the project:
```
flutter create campuswap
cd campuswap
```

### Install dependencies
```
flutter pub get
```

### Connect Flutter to Firebase
```
dart pub global activate flutterfire_cli
flutterfire configure
```

### Run the app
Start your Android emulator, then:
```
flutter run
```

## Screenshots

Screens below show the main app screens and example flows. Each caption describes what is visible in the image.

### Home and product browsing

| Home screen | Search results | Product details |
|---|---|---|
| ![Home screen showing marketplace listings and bottom navigation](Snapshots/home.png) | ![Search screen showing matching product listings](Snapshots/search.png) | ![Product detail screen with listing information and purchase action](Snapshots/product_detail.png) |

The home screen is the entry point for browsing listings. Search narrows listings by keyword, and the product detail view shows information needed before purchase.

### Authentication and profile

| Sign up | Sign in | Profile | Insights dashboard |
|---|---|---|---|
| ![Sign up form for creating an account](Snapshots/sign_up.png) | ![Sign in form for an existing account](Snapshots/sign_in.png) | ![User profile with account and marketplace options](Snapshots/profile.png) | ![Dashboard with listing statistics and category insights](Snapshots/dashboard.png) |

These images cover account creation and login, then the profile area and its listing analytics.

### Listings and AI

| AI-assisted product upload | Sold listing | Purchase restriction |
|---|---|---|
| ![Product upload screen with AI autofill for listing details](Snapshots/uploadwithAIautofill.png) | ![Product listing marked as sold](Snapshots/item%20sold.png) | ![Screen explaining that the current user cannot buy their own listing](Snapshots/cannot%20buy%20my%20product.png) |

The upload screen demonstrates AI autofill, while the other images show a sold item and the restriction against buying one's own product.

### Chat and payments

| AI chat reply | Public profile from chat | Unread chat notification | Payment confirmation |
|---|---|---|---|
| ![Chat screen with AI suggested replies](Snapshots/chatwithAIassistant.png) | ![Another user's public profile opened from chat](Snapshots/chat%20pubProfile.png) | ![Chat inbox with a new message notification](Snapshots/chat_notify.png) | ![Payment screen in the purchase flow](Snapshots/payment.png) |

| Payment successful | Log out |
|---|---|
| ![Successful payment confirmation before continuing to order chat](Snapshots/pay_success.png) | ![Log out confirmation screen](Snapshots/log_out.png) |

These screens show the chat assistance and notification flow, the public profile entry point, and the payment and logout confirmations.
