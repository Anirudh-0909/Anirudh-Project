# Expense Tracker App - Design Guidelines

## Design Approach

**Reference-Based Approach**: Drawing inspiration from premium fintech applications like Revolut, Mint, and YNAB, with a focus on data clarity, functional elegance, and trust-building through visual refinement.

**Core Principle**: "Premium Utility" - Every pixel serves a functional purpose while maintaining sophisticated aesthetics that inspire confidence in financial management.

## Typography System

**Primary Font**: Inter (primary choice) or Poppins (alternative)
- **Display/KPI Numbers**: 48px, weight 700, tabular numerals for consistent digit width
- **Section Headers**: 24px, weight 600, tight letter-spacing (-0.02em)
- **Card Titles**: 16px, weight 600
- **Body Text**: 14px, weight 400, line-height 1.5
- **Metadata/Labels**: 12px, weight 500, uppercase with letter-spacing 0.05em
- **Form Labels**: 14px, weight 500

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, and 12 for consistent rhythm
- Component internal padding: p-4 or p-6
- Section spacing: mb-8 or mb-12
- Form field gaps: space-y-4
- Grid gaps: gap-4 or gap-6

**Container Strategy**:
- Mobile-first with max-width constraints
- Dashboard cards: Full-width with p-4 to p-6 internal spacing
- Forms: max-width of 600px, centered
- Tables/Lists: Full-width with horizontal scroll on overflow

## Component Library

### A. Dashboard Components

**KPI Card**:
- Large centered number with currency symbol
- Subtle label above ("Total Expenses This Month")
- Minimal border or soft shadow (shadow-sm)
- Background with slight elevation
- Compact comparison indicator (% change from last month) below KPI

**Chart Container**:
- Full-width card with p-6
- Chart title aligned left with weight 600
- Chart occupies 300-400px height
- Axis labels at 12px
- Grid lines subtle and minimal
- Use #007BFF for primary data visualization

**Quick Action Grid**:
- 3-column grid on desktop (grid-cols-3), 1-column on mobile
- Each button as elevated card with icon + label
- Icon: 32px, positioned above text
- Generous touch targets (min 56px height)
- Subtle hover lift effect

### B. Expense List/Table

**Card-Based Layout** (Mobile):
- Each expense as individual card with rounded corners
- Top row: Category icon + Category name (left), Amount (right, bold)
- Second row: Merchant name (14px, medium opacity)
- Third row: Date + Payment method (12px, low opacity)
- Swipe actions for edit/delete (or explicit buttons)

**Table Layout** (Desktop/Tablet):
- Headers: 12px uppercase, weight 600, subtle background
- Row height: 56px for comfortable scanning
- Columns: Date (100px), Category (120px), Merchant (flexible), Amount (120px, right-aligned), Payment (100px), Actions (80px)
- Zebra striping or subtle dividers between rows
- Hover state with slight background change

**Filter Bar**:
- Sticky horizontal bar above list
- Dropdown selectors for Month and Category
- Clear visual indication of active filters
- Compact height (48px)

### C. Add Expense Form

**Form Structure**:
- Vertical stacking with space-y-6
- Input field heights: 48px
- Labels positioned above inputs (not floating)
- Helper text below inputs at 12px

**Input Styling**:
- Rounded corners (rounded-lg)
- Border with subtle color, thicker on focus
- Internal padding: px-4 py-3
- Disabled state with reduced opacity

**Category Selector**:
- Icon + text dropdown
- Each option displays category icon + name
- Grid view for category selection on mobile (3 columns)

**Receipt Upload**:
- Drag-and-drop zone with dashed border
- Preview thumbnail (120px square) after upload
- Remove button overlaid on thumbnail

**Submit Button**:
- Full-width on mobile, max-width 240px on desktop
- Height: 48px
- Bold text (weight 600)
- Background: #007BFF with appropriate hover state

### D. Reports Screen

**Layout Structure**:
- Two-column grid on desktop (grid-cols-2), stacked on mobile
- Pie chart card (left/top): Category breakdown
- Line/Bar chart card (right/bottom): Monthly trends

**Chart Cards**:
- Equal height on desktop (min 400px)
- Title + time period selector in header
- Legend positioned below chart
- Export data button (icon + text) in top-right corner

**Category Breakdown Section**:
- List below pie chart showing category name, amount, and percentage bar
- Sorted by highest spend
- Color-coded dots matching pie chart segments

## Navigation Pattern

**Bottom Navigation** (Mobile):
- Fixed at bottom, 56px height
- 4 items: Dashboard, Expenses, Add (elevated FAB-style), Reports
- Active state with #007BFF indicator
- Icons 24px with labels 10px below

**Top Navigation** (Desktop/Tablet):
- Horizontal navigation bar, 64px height
- Logo/app name left-aligned
- Navigation items center or right-aligned
- Export and settings icons in top-right

## Data Visualization

**Chart Aesthetics**:
- Line charts: 2-3px stroke width, rounded line joins
- Pie charts: Subtle segment separation (2px gap)
- Bar charts: Rounded top corners, 16px width
- Axes: Minimal, use subtle grid lines
- Data labels: Only on hover/interaction
- Color palette: Primary #007BFF, use tints/shades for multiple series

## Mobile Optimization

**Touch Targets**: Minimum 48px height for all interactive elements
**Spacing**: Increase padding on smaller screens (p-6 becomes p-4)
**Typography**: Reduce font sizes by 10-15% on mobile while maintaining hierarchy
**Forms**: Full-width inputs with generous vertical spacing (space-y-6)
**Charts**: Reduce height to 240-300px on mobile, enable horizontal scroll if needed

## Animations

**Page Transitions**: Subtle fade (200ms) between screens
**Form Submission**: Button loading state with spinner
**List Actions**: Smooth expand/collapse for filters (300ms ease-in-out)
**Chart Rendering**: Progressive draw-in (500ms) on initial load only
**Avoid**: Excessive micro-interactions, parallax, or distracting effects

## Empty States

**No Expenses Yet**: Centered illustration placeholder (200px), encouraging message, prominent "Add First Expense" button
**No Data for Filter**: Clear message with "Clear Filters" action
**Charts with Insufficient Data**: Show placeholder with explanation

## Accessibility

- Maintain 4.5:1 contrast ratios for text
- Form inputs must have associated labels
- Error states: Red indicator + descriptive text below field
- Success feedback: Subtle toast notification (not intrusive modal)
- Keyboard navigation: Logical tab order, visible focus indicators