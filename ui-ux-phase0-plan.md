# BASIS One - Phase 0 UI/UX Plan

**Project:** BASIS One - School ERP Platform  
**Phase:** 0 - Planning and Technical Foundation  
**Deliverable:** Interface and user experience planning  
**Date:** 2026-12-07  

---

## 1. Visual Direction and Design System Overview

### 1.1 Brand Positioning
- **Target Market:** Private schools in Qatar, future GCC expansion
- **Positioning:** Professional, trustworthy, educational, inclusive
- **Primary Audience:** School administrators, teachers, staff, parents, students
- **Secondary Audience:** Government regulators, parents, prospective families

### 1.2 Design Principles
- **Clarity:** Information hierarchy clear at a glance
- **Inclusivity:** Accessible to all users including those with disabilities
- **Arabic-First:** RTL support built-in from day one
- **Efficiency:** Reduce clicks; key actions within 2-3 steps
- **Trust:** Professional visual language conveying reliability
- **Localization:** Qatari/Arab cultural considerations throughout

### 1.3 Design System Foundations

| Aspect | Recommendation | Rationale |
|---|---|---|
| **Color System** | Tailwind CSS with extended palette | Leverage existing stack; add Qatari flag colors as accent |
| **Typography** | Inter font family, Arabic numeral support | Modern, readable; supports Arabic Devanagari numerals |
| **Spacing** | 4px scale (4, 8, 12, 16, 24, 32, 48) | Consistent rhythm; works with grid system |
| **Border Radius** | 4px (small), 8px (medium), 12px (large) | Soft, professional look; avoids pill shapes unless intentional |
| **Shadows** | None or very subtle (0 1px 2px rgba(0,0,0,0.05)) | Clean, flat design appropriate for enterprise |
| **Animation** | 150ms ease-out, reduce-motion supported | Subtle feedback without distraction; accessibility-friendly |

### 1.4 Color Palette (Tailwind Extend)

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        basis: {
          50: #f8f9fa,
          100: #e9ecef,
          200: #dee2e6,
          300: #ced4da,
          400: #adb5bd,
          500: #6c757d,
          600: #495057,
          700: #343a40,
          800: #212529,
          900: #1a1d20,
          950: #000000,
        },
        qatar: {
          green: '#006843',       // Flag green
          maroon: '#882929',      // Flag maroon
          white: '#ffffff',       // Flag white
          black: '#000000',       // Flag black
        },
        accent: {
          primary: '#3b82f6',     // Blue-500 for actions
          secondary: '#10b981',   // Green-500 for success
          warning: '#f59e0b',     // Amber-500 for warnings
          error: '#ef4444',       // Red-500 for errors
        },
        neutral: {
          slate: '#0f172a',       // Darkest for text on light bg
          glass: 'rgba(255, 255, 255, 0.05)', // Glass effects
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        arabic: ['Tajawal', 'Arabic Typesetting', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      }
    }
  }
}
```

---

## 2. Dashboard Layout Recommendations

### 2.1 Core Dashboard Principle
- **Role-specific dashboards:** Each user role sees a tailored dashboard
- **Unified layout structure:** Consistent positioning of common elements
- **Key metrics first:** Most important data visible without scrolling
- **Action-oriented:** Primary CTA prominent

### 2.2 Dashboard Layout by Role

#### A. School Administrator Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│  🏫 School Name / Logo           Notifications (bell)       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   Quick Stats   │  │   Upcoming      │  │  Recent     │ │
│  │   Cards (4)     │  │   Events        │  │   Activity  │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                   Quick Actions                     │ │
│  │   [Add Student] [Add Staff] [View Reports]         │ │
│  └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│  │  Recent Enrollments  │  │  System Status        │ │
│  │  (table/summary)     │  │  (health indicators)│ │
│  └─────────────────────────────────────────────────────┘ │
│  Footer with quick links                               │
└─────────────────────────────────────────────────────────────┘
```

#### B. Teacher Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│  👩‍🏫 Teacher Name              Logout                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐                 │
│  │  Today's Schedule│  │  My Classes       │                 │
│  └─────────────────┘  └─────────────────┘                 │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Recent Assignments / Grading Tasks             │ │
│  └─────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│  │  Quick Stats: Attendance, Grades submitted        │ │
│  └─────────────────────────────────────────────────────┘ │
│  Footer                                             │
└─────────────────────────────────────────────────────────────┘
```

#### C. Parent Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│  👨‍👩‍👧‍👦 Child Name / Class     Notifications               │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐                 │
│  │  Academic Progress│  │  Upcoming Events│                 │
│  └─────────────────┘  └─────────────────┘                 │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Fee Status       │  │  Transportation │ │
│  └─────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│  │  Recent Messages from Teacher                   │ │
│  └─────────────────────────────────────────────────┘ │
│  Footer with quick links                           │
└─────────────────────────────────────────────────────────────┘
```

#### D. Student Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│  👨‍🎓 Student Name              Logout                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐                 │
│  │  Today's Classes│  │  Assignments    │                 │
│  └─────────────────┘  └─────────────────┘                 │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Grades & Attendance                          │ │
│  └─────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│  │  Quick Stats: Attendance %, upcoming tests      │ │
│  └─────────────────────────────────────────────────┘ │
│  Footer                                             │
└─────────────────────────────────────────────────────────────┘
```

#### E. Staff Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│  📋 Staff Name                 Notifications               │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐                 │
│  │  Quick Stats    │  │  Pending Tasks  │                 │
│  └─────────────────┘  └─────────────────┘                 │
│  ┌─────────────────────────────────────────────────┐ │
│  │  System Tasks awaiting completion               │ │
│  └─────────────────────────────────────────────────┘ │
│  Footer                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Dashboard Component Structure
- **Card component:** Consistent with shadcn/ui, with header/body/footer slots
- **Stat Card:** Number + trend arrow + small description
- **Quick Action Button:** Primary/secondary variants, icon + label
- **Notification Badge:** Dot + count, accessible color contrast
- **Recent Activity:** List with avatar/icon, timestamp, action description

---

## 3. Navigation Structure Proposal

### 3.1 Global Navigation (Top Level)
```
Home | Schools | Classes | Students | Staff | Finance | Reports | Settings
```

### 3.2 Role-Based Navigation Menus

#### A. Administrator Full Navigation
```
┌─────────────────────────────────────────────────────────────┐
│  BASIS One                                     Notifications │
├─────────────────────────────────────┬─────────────────────┤
│  📁 Schools                              🔔 3            │
├─────────────────────────────────────┼─────────────────────┤
│  Home  |  Dashboard  |  Schools       |  Staff        │
│  Classes |  Students   |  Attendance    │  Timetable    │
│  Finance | Reports    |  Results       │  Library      │
│  Settings                            │  Transport    │
└─────────────────────────────────────┴─────────────────────┘
```

#### B. Teacher Navigation
```
┌─────────────────────────────────────────────────────────────┐
│  BASIS One                                     Notifications │
├─────────────────────────────────────┬─────────────────────┤
│  📁 My Classes                                🔔 2            │
├─────────────────────────────────────┼─────────────────────┤
│  Home  |  Dashboard  |  Classes        │  Grades       │
│  Students   |  Attendance   │  Assignments   │  Messages     │
│  Timetable  │  Results        │  Resources     │  Profile      │
└─────────────────────────────────────┴─────────────────────┘
```

#### C. Parent Navigation
```
┌─────────────────────────────────────────────────────────────┐
│  BASIS One                                     Notifications │
├─────────────────────────────────────┬─────────────────────┤
│  📁 My Children                                 🔔 1            │
├─────────────────────────────────────┼─────────────────────┤
│  Home  |  Dashboard  |  Profile        │  Messages       │
│  Academic   |  Fees         │  Events        │  Settings       │
│  Transport  |  Conduct    │  Results       │                 │
└─────────────────────────────────────┴─────────────────────┘
```

#### D. Student Navigation
```
┌─────────────────────────────────────────────────────────────┐
│  BASIS One                                     Notifications │
├─────────────────────────────────────┬─────────────────────┤
│  📁 My Classes                                  🔔 0            │
├─────────────────────────────────────┼─────────────────────┤
│  Home  |  Dashboard  |  Subjects       │  Library        │
│  Assignments  │  Grades         │  Schedule      │  Profile        │
│  Conduct      │  Attendance     │                │                 │
└─────────────────────────────────────┴─────────────────────┘
```

### 3.3 Navigation Design Principles
- **Consistent placement:** Same structure across roles where possible
- **Breadcrumb trail:** Always show current location
- **Search everywhere:** Global search accessible from any page
- **Quick access:** Frequently used items in favorites/pinned
- **Arabic-aware:** Navigation text supports Arabic localization from start

### 3.4 Mobile Navigation
- **Hamburger menu:** Slide-out drawer with full navigation
- **Bottom navigation bar** (max 5 primary items):
  - Home
  - Dashboard
  - Profile
  - Messages
  - Settings
- **Responsive:** Top navigation collapses to hamburger below 768px

---

## 4. Accessibility Compliance Plan

### 4.1 WCAG 2.2 Level AA Target
- **Minimum compliance:** WCAG 2.2 Level AA
- **Aspirational goal:** Some AAA criteria where feasible
- **Legal requirement:** Qatar National e-Accessibility Standards

### 4.2 Accessibility Categories

| WCAG Principle | Level | Specific Requirements |
|---|---|---|
| **Perceivable** | AA | - Text contrast: 4.5:1 minimum, 3:1 for large text (18pt+) <br> -Resize text: 200% without assistive tech <br> -Images: alt text required <br> -Language: lang attribute on <html> |
| **Operable** | AA | - Keyboard navigation: All functionality via keyboard <br> -Focus visible: 3px minimum focus ring <br> -Timing: No time limits or extendable <br> -Seizures: No flashing >3 times/second |
| **Understandable** | AA | -Language: Clear, simple language <br> -Consistent navigation <br> -Error prevention: Confirmation for destructive actions <br> -Input labels: Associated with form controls |
| **Robust** | AA | -Valid HTML <br> -ARIA roles/labels where needed <br> -Compatible with screen readers |

### 4.3 Implementation Requirements

#### Color Contrast
- All text/background combinations must meet 4.5:1 contrast ratio
- Large text (18pt+, 14pt bold): 3:1 minimum
- Use `contrast-utility` Tailwind class for verification

#### Keyboard Navigation
- `tabindex` management: Only interactive elements have tabIndex > 0
- Focus order: Logical, document flow order
- Focus ring: `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary`
- Escape: Close modals/drawers with Esc key

#### Screen Reader Support
- All images: descriptive alt text (empty string `""` if decorative)
- Form labels: `<label>` associated via `for` or nesting
- Landmark roles: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- Live regions: `role="status"` for notifications, `aria-live="polite"` for updates

#### Arabic Support Considerations
- `dir="auto"` on container for mixed LTR/RTL content
- Arabic font rendering: Tajawal/Amiri font family
- Numeral formatting: Arabic-Indic numerals optionally supported
- Text direction: `direction` and `text-align` based on language

#### Touch Targets
- Minimum 44px × 44px touch targets
- Spacing between touch targets: minimum 8px
- Gesture alternatives: Provide keyboard/click alternatives

### 4.4 Accessibility Testing Checklist
- [ ] Automated: axe-core, Lighthouse, TAWC
- [ ] Manual: Keyboard-only navigation through entire app
- [ ] Screen reader: NVDA (Windows), VoiceOver (macOS/iOS)
- [ ] Color contrast: Checker Plus, WebAIM contrast checker
- [ ] Arabic: NVDA/Arabic screen reader compatibility
- [ ] Responsive: Mobile, tablet, desktop breakpoints
- [ ] Reduce motion: Honor `prefers-reduced-motion` media query

---

## 5. RTL Layout Strategy and Considerations

### 5.1 Core RTL Principles
- **Mirror layout:** Everything that is visually asymmetric mirrors
- **Logical properties:** Use `inline-start`, `inline-end`, `block-start`, `block-end` instead of `left`/`right`
- **CSS logical properties:** `margin-inline-start`, `padding-block-end`, etc.
- **Direction-aware components:** Some components need different variants

### 5.2 RTL CSS Implementation

```css
/* Base direction */
html[dir="rtl"] {
  /* Mirror margin/padding */
  .margin-left { margin-inline-start: var(--spacing); }
  .margin-right { margin-inline-end: var(--spacing); }
  .padding-left { padding-inline-start: var(--spacing); }
  .padding-right { padding-inline-end: var(--spacing); }
  
  /* Text alignment */
  text-align: right;
  
  /* Order reversal for flex */
  .flex { flex-direction: row-reverse; }
  .flex-column { flex-direction: column-reverse; }
  
  /* SVG icons that indicate direction */
  svg.icon-arrow { transform: scaleX(-1); }
  
  /* Data tables */
  th { text-align: right; }
  td { text-align: right; }
}

/* RTL-specific utilities */
.rtl\:margin-inline-start { margin-inline-start: 1rem; }
.rtl\:text-align { text-align: right; }
.rtl\:flex-direction { flex-direction: row-reverse; }
```

### 5.3 Components Requiring RTL Attention

| Component | RTL Consideration |
|---|---|
| **Navigation** | Items reverse order; dropdown positions mirror |
| **Data Tables** | Column order visually reverses; alignment changes to right |
| **Progress Bars** | Direction of growth may reverse (left-to-right vs right-to-left) |
| **Charts/Graphs** | Legend position, data label positioning mirrors |
| **Modals/Overlays** | Form element ordering; textarea direction |
| **Accordions** | Icon rotation may need to reverse |
| **Breadcrumbs** | Separator position; item order reverses |
| **Pagination** | Prev/Next labels swap; numeric order may mirror |
| **Search Results** | Highlight positioning in Arabic text |

### 5.4 Direction Detection Strategy
```html
<!-- Apply dir based on user language preference -->
<html lang="ar" dir="rtl">
  <!-- Or dynamically based on selected language -->
  <html lang="en" dir="ltr"> <!-- English -->
  <html lang="ar" dir="rtl">  <!-- Arabic -->
</html>
```

### 5.5 Mixed LTR/RTL Content
- Use `dir="auto"` on container elements
- Handle embedded LTR (English numbers, domain names) within RTL context
- Arabic-Indic numerals vs Western numerals consistency

### 5.6 Testing RTL
- Visual: Full page mirroring verification
- Functional: All interactions work in RTL
- Screen reader: Arabic language context announced correctly
- Mixed content: LTR elements within RTL pages

---

## 6. School Role-Specific UI Patterns

### 6.1 Administrator UI Patterns

| Feature | Pattern | Rationale |
|---|---|---|
| **Multi-school selection** | Top app bar selector + breadcrumb | Quick school switching |
| **Data tables** | Filterable, sortable, with export | Large datasets common |
| **Action menus** | Ellipsis menu (`...`) per item | Dense information layout |
| **Modals** | Full-width on mobile, centered on desktop | Space efficiency |
| **Status indicators** | Pill-shaped with color coding | Quick visual status |
| **Bulk actions** | Checkbox selection + batch operations | Administrative efficiency |

### 6.2 Teacher UI Patterns

| Feature | Pattern | Rationale |
|---|---|---|
| **Grade entry** | Inline editing with inline-save | Quick, frequent use |
| **Attendance** | Quick-select buttons (Present/Absent) | Fast classroom use |
| **Assignment list** | Card-based with progress bars | Visual progress at a glance |
| **Timetable** | Weekly grid view | Familiar schedule format |
| **Message composition** | Drawer/slide-in from right | Non-disruptive |

### 6.3 Parent UI Patterns

| Feature | Pattern | Rationale |
|---|---|---|
| **Student cards** | Clickable summary cards | Quick overview |
| **Fee payments** | Progress bar + payment buttons | Visual spending status |
| **Homework alerts** | Expandable cards per child | Organized per-student view |
| **Communication** | Threaded message interface | Familiar conversation flow |
| **Profile editing** | Step wizard | Guided process |

### 6.4 Student UI Patterns

| Feature | Pattern | Rationale |
|---|---|---|
| **Dashboard** | Widget-based customizable | Student preference |
| **Timetable** | Daily card flip animation | Engaging UI |
| **Marks/Grades** | Progress bars per subject | Visual achievement |
| **Announcements** | Card stack with swipe | Mobile-native feel |
| **Exam schedule** | Calendar view with details | Familiar format |

### 6.5 Staff UI Patterns

| Feature | Pattern | Rationale |
|---|---|---|
| **Task management** | Kanban-style board | Visual workflow |
| **Inventory** | Listing with quick actions | Operational efficiency |
| **Report generation** | Parameter form + one-click run | Streamlined process |
| **System monitoring** | Dashboard with health cards | Operational awareness |

---

## 7. Color, Typography, Spacing System

### 7.1 Color System (Detailed)

```
basis-50:  #f8f9fa   (backgrounds, subtle)
basis-100: #e9ecef  (dividers, disabled)
basis-200: #dee2e6  (borders, low emphasis)
basis-300: #ced4da  (placeholder text)
basis-400: #adb5bd  (muted text)
basis-500: #6c757d  (secondary text)
basis-600: #495057  (primary text - default)
basis-700: #343a40  (primary text - strong)
basis-800: #212529  (heading text)
basis-900: #1a1d20  (darkest text, code blocks)
basis-950: #000000  (maximum contrast)

qatar-green: #006843  (primary brand, links)
qatar-maroon: #882929 (secondary accent, highlights)
qatar-white: #ffffff  (card backgrounds)
qatar-black: #000000  (text on white backgrounds)

accent-primary: #3b82f6 (actions, primary buttons)
accent-success: #10b981 (success states, positive actions)
accent-warning: #f59e0b (warnings, alerts)
accent-error: #ef4444 (errors, destructive actions)
```

### 7.2 Typography System

| Scale | CSS | Usage |
|---|---|---|
| `text-xs` | 0.75rem (12px) | Captions, meta info |
| `text-sm` | 0.875rem (14px) | Body text, secondary |
| `text-base` | 1rem (16px) | Default body text |
| `text-lg` | 1.125rem (18px) | Large body, article text |
| `text-xl` | 1.25rem (20px) | Headings, section titles |
| `text-2xl` | 1.5rem (24px) | Major headings |
| `text-3xl` | 1.875rem (30px) | Page titles |
| `text-4xl` | 2.25rem (36px) | Hero headings |

- **Font family:** `Inter` for LTR, `Tajawal` for Arabic
- **Line height:** 1.5 (base), 1.3 (headings)
- **Letter tracking:** `tracking-wider` for headings, normal for body
- **Arabic support:** Tajawal font weights 200-800, proper ligatures

### 7.3 Spacing System (4px Scale)

| Scale | CSS | Spacing |
|---|---|---|
| `p-0` | 0 | No spacing |
| `p-1` | 0.25rem (4px) | Tight spacing |
| `p-2` | 0.5rem (8px) | Standard spacing |
| `p-3` | 0.75rem (12px) | Medium spacing |
| `p-4` | 1rem (16px) | Large spacing |
| `p-6` | 1.5rem (24px) | Section spacing |
| `p-8` | 2rem (32px) | Large gaps |
| `p-12` | 3rem (48px) | Section divider |

- **Grid gap:** `gap-2` to `gap-6`
- **Border radius:** `rounded-sm` (4px), `rounded` (8px), `rounded-lg` (16px)
- **Shadows:** `shadow-sm`, `shadow`, `shadow-lg` (optional, minimal use)

### 7.4 Responsive Breakpoints

| Breakpoint | min-width | Utility prefix |
|---|---|---|
| `sm` | 640px | `sm:` |
| `md` | 768px | `md:` (tablet) |
| `lg` | 1024px | `lg:` (desktop) |
| `xl` | 1280px | `xl:` (large desktop) |
| `2xl` | 1536px | `2xl:` |

---

## 8. Component Library Recommendations

### 8.1 Core Component Set (shadcn/ui + Custom Extensions)

| Category | Components | Priority |
|---|---|---|
| **Fundamental** | Button, Input, Select, Textarea, Checkbox, Radio Group | Critical |
| **Data Display** | Card, Table, Tabs, Accordion, Alert, Badge | Critical |
| **Navigation** | Drawer, Dropdown Menu, Breadcrumb, Pagination | High |
| **Feedback** | Toaster/Toast, Progress Loader, Skeleton, Modal | High |
| **Layout** | Container, Grid, Collapsible, Tabs | High |
| **Form** | Form, Field, Label, Error Message, FormActions | Critical |
| **Display** | Avatar, Image, Divider, Separator | Medium |

### 8.2 Arabic/RTL-Specific Components

| Component | RTL Considerations |
|---|---|
| **Dropdown Menu** | Items reverse; arrow icon mirrors |
| **Pagination** | Prev/Next icons swap; numeric order |
| **Data Table** | Columns right-aligned; row actions side |
| **Progress Bar** | Growth direction may reverse |
| **Tabs** | Label order reverses; indicator position |
| **Accordion** | Icon rotation direction |
| **Calendar/DatePicker** | Arabic month names; Hijri support optional |
| **Slider/Range** | Track direction may reverse |

### 8.3 Custom Component Additions

#### A. Stat Card Component
```typescript
// components/ui/stat-card.tsx
import { CardContent, CardHeader, CardTitle } from "@/components/ui/card";

interface StatCardProps {
  label: string;
  value: string | number;
  change?: { value: number; positive: boolean; label?: string };
  icon?: React.ComponentType;
}

export function StatCard({ label, value, change, icon }: StatCardProps) {
  return (
    <Card className="p-4 bg-basis-50 rounded-xl">
      <CardHeader>
        <div className="flex items-baseline justify-between">
          <span className="text-basis-500 text-sm">{label}</span>
          {icon && <icon className="text-qatar-green text-xs" />}
        </div>
      </CardHeader>
      <CardContent>
        <p className="text-3xl font-bold text-basis-900 my-2">
          {typeof value === 'number' ? value.toLocaleString() : value}
        </p>
        {change && (
          <p className="text-sm">
            {change.positive ? '↑' : '↓'} {change.value} {change.label || ''}
          </p>
        )}
      </CardContent>
    </Card>
  );
}
```

#### B. Notification Banner Component
```typescript
// components/ui/notification-banner.tsx
import { AlertTriangle, AlertCircle } from "lucide-react";

interface NotificationBannerProps {
  type: 'info' | 'success' | 'warning' | 'error';
  message: string;
  action?: { label: string; onClick: () => void };
}

export function NotificationBanner({ type, message, action }: NotificationBannerProps) {
  const icon = {
    info: 'Info',
    success: 'CheckCircle',
    warning: 'AlertTriangle',
    error: 'AlertCircle'
  }[type];

  return (
    <div className="border-l-4 basis-{type === 'success' ? 'green' : type === 'error' ? 'red' : type === 'warning' ? 'amber' : 'blue-500'} bg-basis-{type === 'success' ? '100' : type === 'error' ? '100' : type === 'warning' ? '50' : '100'} text-basis-900 p-3 mb-4 flex items-center gap-3">
      <svg className="text-24">{icon}</svg>
      <span>{message}</span>
      {action && (
        <button onClick={action.onClick} className="ml-auto text-qatar-blue font-medium underline">
          {action.label}
        </button>
      )}
    </div>
  );
}
```

#### C. Language Switcher Component
```typescript
// components/ui/language-switcher.tsx
export function LanguageSwitcher() {
  return (
    <div className="relative inline-block">
      <button 
        onClick="setEventListener('click', () => { /* toggle menu */ })"
        className="flex items-center gap-2 px-3 py-1 rounded-md text-sm basis-600 hover:bg-basis-100"
      >
        <span className="lang-icon" aria-label="Language"></span>
        English
        <svg className="w-3 h-3 transform rotate-180" aria-hidden="true">
          <polygon points="0 4 6 0 6 8"></polygon>
        </svg>
      </button>
      <ul dir="rtl" className="absolute right-0 mt-2 w-48 rounded-md bg-basis-50 shadow-lg p-1 z-10 basis-[dir:rtl]">
        <li>
          <button 
            onClick="i18n.setLocale('en')"
            className="w-full text-left py-1.5 px-2 text-sm basis-600 hover:bg-basis-100"
          >
            English (en)
          </button>
        </li>
        <li>
          <button 
            onClick="i18n.setLocale('ar')"
            className="w-full text-right py-1.5 px-2 text-sm basis-600 hover:bg-basis-100 basis-[dir:rtl]"
          >
            العربية (ar)
          </button>
        </li>
      </ul>
    </div>
  );
}
```

### 8.4 Design Token Configuration (Tailwind)

```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'selector'
  content: [
    './index.html',
    './src/**/*.{js,ts,jsx,tsx}',
    './node_modules/@/components/**/*.{js,ts,jsx,tsx}',
  ],
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        arabic: ['Tajawal', 'Amiri', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      colors: {
        basis: { /* 50-950 scale */ },
        qatar: { green, maroon, white, black },
        accent: { primary, secondary, warning, error },
      },
      screens: {
        sm: '640px',
        md: '768px',
        lg: '1024px',
        xl: '1280px',
        '2xl': '1536px',
      },
      borderRadius: {
        sm: '4px',
        DEFAULT: '8px',
        lg: '16px',
        xl: '24px',
      },
      boxShadow: {
        sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
        DEFAULT: '0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.05)',
        lg: '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
      },
    },
  },
}
```

---

## 9. Summary and Recommendations

### 9.1 Key Design Decisions
1. **WCAG 2.2 Level AA compliance** as minimum target
2. **Arabic/RTL support built-in from launch** — not an afterthought
3. **Inter + Tajawal** font stack for bilingual support
4. **Tailwind CSS** with custom basis color palette and Qatar branding
5. **shadcn/ui** as base component library with extensions
6. **4px spacing scale** for consistent rhythm
7. **Role-specific dashboards** with shared structural patterns

### 9.2 Immediate Next Steps (Post-Phase 0)
1. Create design system documentation with all tokens
2. Implement core component library with RTL support
3. Set up internationalization with next-intl for Arabic/English
4. Build accessible form and validation patterns
5. Create dashboard templates for each role
6. Establish accessibility testing procedures

### 9.3 Risks and Mitigations
| Risk | Mitigation |
|---|---|
| Arabic font rendering inconsistencies | Test with Tajawal/Amiri; fallback to system fonts |
| RTL layout bugs in complex components | Dedicated RTL testing on every component |
| Mixed LTR/RTL content issues | Use `dir="auto"` where needed; test thoroughly |
| Accessibility regressions | Automated testing in CI; manual screen reader checks |
| Budget overruns on design system | Leverage Tailwind/shadcn/ui free; prioritize core components |

### 9.4 Founder/CTO Review Points
- Approve color palette (especially Qatar flag integration)
- Confirm WCAG AA target acceptance
- Review component library scope vs. $0 budget
- Approve Arabic language support strategy
- Confirm responsive breakpoint choices

---

*End of Phase 0 UI/UX Plan*  