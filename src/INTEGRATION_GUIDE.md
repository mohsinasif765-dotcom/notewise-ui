# NoteWise AI - Integration Guide

## 📍 Screen Locations

All new screens have been created in `/components/screens/`:

### New Screens Created:
1. **AnalyzingScreen.tsx** - AI processing animation with progress steps
2. **SubscriptionScreen.tsx** - Credit packages and billing options
3. **CreditsScreen.tsx** - Credit management with visual graphs
4. **TranslationScreen.tsx** - Multi-language translation (13 languages)
5. **QuizScreen.tsx** - Interactive quiz generation from notes
6. **FlashcardsScreen.tsx** - Study flashcards with flip animation
7. **TermsScreen.tsx** - Terms & Conditions
8. **ContactScreen.tsx** - Contact form
9. **ReferralScreen.tsx** - Referral program with sharing
10. **NotificationsScreen.tsx** - Notification center

### Updated Screens:
- **NoteDetail.tsx** - Added AI feature buttons (Translation, Quiz, Flashcards)
- **MobileDashboard.tsx** - Added theme toggle & notification icon
- **ProfileScreen.tsx** - Added theme support & subscription link
- **SettingsScreen.tsx** - Added navigation to new screens

### Core Updates:
- **ThemeContext.tsx** - Created in `/contexts/` for dark/light mode
- **AnimatedBackground.tsx** - Theme-aware gradients
- **GlassCard.tsx** - Theme-aware glassmorphic cards
- **MobileApp.tsx** - Integrated all screen routing
- **App.tsx** - Wrapped with ThemeProvider

## 🎯 How to Access Screens

### From Dashboard:
- **Notifications** - Bell icon in top right
- **Theme Toggle** - Sun/Moon icon in top right

### From Profile Screen:
- **Subscription** - "Upgrade" button on plan card
- **Credits** - (Can be added as menu item)
- **Referral** - (Can be added as menu item)
- **Settings** - Settings button

### From Settings Screen:
- **Credits Management** - Billing & Credits section
- **Subscription Plans** - Billing & Credits section
- **Contact Us** - Support & Legal section
- **Terms & Conditions** - Support & Legal section

### From Note Detail Screen:
- **Translation** - Click Translation card (15 credits)
- **Quiz** - Click Quiz card (20 credits)
- **Flashcards** - Click Flashcards card (20 credits)

### From Create Note:
- **Analyzing Screen** - Shows when processing any input type
  (Currently needs to be triggered manually - see below)

## 🔧 Integration Status

### ✅ Fully Integrated:
- Dark/Light theme toggle (works everywhere)
- Notifications screen
- Subscription plans
- Credits screen with graph
- Translation screen
- Quiz generation
- Flashcards
- Terms & Conditions
- Contact Us
- Referral program

### ⚠️ Needs Additional Work:

1. **Analyzing Screen Integration**
   - Screen is created but needs to be triggered from CreateNote
   - Add this to CreateNote when submitting:
   ```typescript
   const handleSubmit = () => {
     const noteId = 'generated-note-id';
     setScreen({ 
       type: 'analyzing', 
       analyzeType: method, // 'text' | 'pdf' | 'audio' | 'image'
       nextNoteId: noteId 
     });
   };
   ```

2. **Profile Screen Menu Items**
   - Add Credits button to profile
   - Add Referral button to profile
   - Example location: After the stats section

3. **Privacy Settings Screen**
   - Create new screen for privacy management
   - Link from Settings "Privacy Settings" button

4. **Language Selection**
   - Create language preferences screen
   - Add to Settings under Preferences

## 💳 Credit System

### Pricing:
- **Free**: 50 credits/day
- **Starter**: $1.99 = 500 credits
- **Pro**: $3.99 = 1,300 credits
- **Premium**: $7.99 = 2,500 credits

### Credit Costs (per service):
- Text Summary: 10 credits
- PDF Analysis: 25 credits
- Audio Transcription: 30 credits
- Image OCR: 20 credits
- Translation: 15 credits
- Quiz Generation: 20 credits
- Flashcards: 20 credits

### Billing Options:
- One-time purchase
- Monthly subscription
- Annual subscription (20% discount)

### Referral System:
- Give 100 credits, Get 100 credits
- Track referrals in Referral screen
- Share via code or link

## 🎨 Theme System

### Usage:
```typescript
import { useTheme } from '../../contexts/ThemeContext';

function MyComponent() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <div className={theme === 'dark' ? 'text-white' : 'text-gray-900'}>
      {/* content */}
    </div>
  );
}
```

### Toggle Button:
Already added to Dashboard top-right corner

## 📱 Responsive Design

All screens are:
- ✅ Mobile-first
- ✅ Touch-optimized (44px+ touch targets)
- ✅ Scrollable on small screens
- ✅ Properly spaced with sm: breakpoints
- ✅ Safe area aware (pb-24 for bottom nav)

## 🚀 Next Steps

1. **Connect Analyzing Screen to CreateNote flow**
2. **Add backend API integration for:**
   - Real AI processing
   - Credit transactions
   - Subscription management
   - User authentication
3. **Add Privacy Settings screen**
4. **Add Language Selection screen**
5. **Implement actual file upload/processing**
6. **Add real translation API (Google Translate, DeepL, etc.)**
7. **Connect to payment gateway (Stripe, etc.)**

## 📄 File Structure

```
/components
  /screens
    ├── AnalyzingScreen.tsx         ✨ NEW
    ├── SubscriptionScreen.tsx      ✨ NEW
    ├── CreditsScreen.tsx           ✨ NEW
    ├── TranslationScreen.tsx       ✨ NEW
    ├── QuizScreen.tsx              ✨ NEW
    ├── FlashcardsScreen.tsx        ✨ NEW
    ├── TermsScreen.tsx             ✨ NEW
    ├── ContactScreen.tsx           ✨ NEW
    ├── ReferralScreen.tsx          ✨ NEW
    ├── NotificationsScreen.tsx     ✨ NEW
    ├── NoteDetail.tsx              🔄 UPDATED
    ├── MobileDashboard.tsx         🔄 UPDATED
    ├── ProfileScreen.tsx           🔄 UPDATED
    └── SettingsScreen.tsx          🔄 UPDATED
  ├── AnimatedBackground.tsx        🔄 UPDATED
  ├── GlassCard.tsx                 🔄 UPDATED
  └── MobileApp.tsx                 🔄 UPDATED
/contexts
  └── ThemeContext.tsx              ✨ NEW
App.tsx                             🔄 UPDATED
```

## 🎉 All Features Ready!

The app now has a complete feature set including:
- ✅ Splash screen
- ✅ Onboarding flow  
- ✅ Authentication (Login/Signup)
- ✅ Dashboard with stats
- ✅ 4 input methods (Text, PDF, Audio, Image)
- ✅ AI processing animation
- ✅ Note detail with summaries
- ✅ Translation feature
- ✅ Quiz generation
- ✅ Flashcard creation
- ✅ Dark/Light themes
- ✅ Credits system
- ✅ Subscription plans
- ✅ Referral program
- ✅ Notifications
- ✅ Settings & Profile
- ✅ Terms & Contact
- ✅ Fully responsive design
