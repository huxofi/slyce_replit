# Slyce.app Design Guidelines

## Design Approach
**Reference-Based**: Cyber-luxury aesthetic inspired by Homecubes.io (Neo-Brutalist/Web3), combined with fractional real estate platforms like Fractional.app and Claravest for content structure.

**Core Principle**: "Digital-native premium" - avoiding traditional banking/Bootstrap aesthetics in favor of an edgy, Gen Z-focused visual language that positions real estate ownership as a lifestyle flex.

## Color System
- **Canvas**: Obsidian Black (#050505) - primary background
- **Surface**: Gunmetal (#121212) - cards, modals, elevated surfaces
- **Primary Accent**: Electric Lime (#CCFF00) - CTAs, pricing, high-contrast elements
- **Secondary Accent**: Cyber Violet (#8A2BE2) - gradients, hover states
- **Text**: White (#FFFFFF) headings, Grey-400 (#9CA3AF) body text

## Typography
- **Headings**: Monument Extended or Thunder (wide, bold, uppercase)
- **Data/Financial**: Space Mono or JetBrains Mono (monospace for numbers)
- **Body Text**: Inter (readable paragraphs)

Hierarchy:
- H1: 48-64px (desktop), 32-40px (mobile), uppercase, wide tracking
- H2: 36-48px, uppercase
- Body: 16-18px, line-height 1.6
- Data Points: 14-16px monospace

## Spacing System
Tailwind units: 4, 8, 12, 16, 20, 24, 32 (p-4, m-8, gap-12, py-20, etc.)
- Section padding: py-20 to py-32 desktop, py-12 mobile
- Card padding: p-6 to p-8
- Grid gaps: gap-4 to gap-8

## Structural Elements
- **Borders**: 1px solid white at 20% opacity for "blueprint" feel
- **Glassmorphism**: backdrop-blur-lg (16-20px) on navbars, overlays, modals
- **Background Grids**: Visible grid lines (subtle, 1px, 10% opacity) to emphasize fractional concept
- **Cards**: Dark (bg-[#121212]) with thin borders, 16:9 images, hover lift effects

## Layout System

### Global Navigation (Sticky)
- Logo left (SVG, animated on hover)
- Center links: How It Works | Properties | Meet Anna
- Right: "Login" (text link) + "Join Us" (Electric Lime button)
- Mobile: Hamburger → full-screen overlay menu
- Height: 80px desktop, 64px mobile
- Glassmorphism background when scrolled

### Page Structures

**Home Page**:
1. Hero (full viewport): Background video with dark overlay (60% opacity), centered H1 with rotating text, dual CTAs
2. Value Prop Section: 3-column Bento-box grid (asymmetric heights for visual interest)
3. Featured Carousel: Horizontal scroll, cards expand on hover (scale 1.02)

**Properties Grid**:
- Sticky filter bar below nav (Location, Type, Budget, Squad-Ready dropdowns)
- 3-column grid desktop, 2-column tablet, 1-column mobile
- Cards: Image top, badge overlay (top-left), title, 3-stat grid, progress bar, CTA

**How It Works**:
- Vertical timeline with central Electric Lime progress line (fills on scroll)
- Alternating left/right content blocks (text on one side, visual on other)
- 4 steps with generous vertical spacing (min-h-screen per step)

**Meet Anna (Scrollytelling)**:
- 4 full-screen scenes with scroll-triggered animations
- Scene 1-2: Monochrome illustrations
- Scene 3-4: Full color photography
- Text overlays with staggered fade-ins

**Join Us**:
- Split screen (50/50 desktop, stacked mobile)
- Left: 3D animated member card visual
- Right: Form with gradient border, gamification messaging

### Footer
4-column grid (Product, Legal, Community, Social)
- Tagline: "Go Fractional or Go Full" (uppercase, Electric Lime)
- Social icons: Discord, X, TikTok
- Legal disclaimer in small text

## Component Library

**Buttons**:
- Primary: Electric Lime bg, black text, px-8 py-4, rounded-lg, hover scale 1.05 with lime glow
- Secondary: Transparent with lime border, white text, same dimensions
- Text Links: White with lime underline on hover

**Property Cards**:
- Dark surface (#121212), 1px border (20% white)
- 16:9 image with hover video preview
- Badges: Small, rounded-full, lime bg or pulse animation for "Selling Fast"
- Data grid: 3 columns (Entry Price, ROI, Occupancy) with monospace numbers
- Progress bar: 4px height, lime fill, grey background

**Input Fields**:
- Dark bg (#050505), lime border on focus
- Placeholder text: grey-400
- Label: uppercase, small, lime color

**Modals/Overlays**:
- Glassmorphism background (backdrop-blur-xl)
- Dark surface with lime accent border
- Close button: top-right, white with hover lime

## Animation Guidelines

**Page Transitions**: 
- Fade + slide (300ms duration)
- Entry: opacity 0→1, x: -20→0
- Exit: opacity 1→0, x: 0→20

**Hover Effects**:
- Buttons/Cards: scale 1.05, add lime box-shadow
- Spring transition (stiffness: 300)

**Scroll Animations**:
- Stagger children by 0.2s
- whileInView for vertical roadmap and Meet Anna sections
- Progress line fills based on scroll progress (0-100%)

**Text Reveals**:
- Character-by-character with 0.05s stagger for hero headline

## Images

**Hero Section**: 
Full-width background video montage (luxury properties: Dubai hotels, Bali villas, London apartments) with 60% dark overlay. Fallback: High-quality still image of Dubai hotel exterior at dusk.

**Property Cards**: 
16:9 professional photography of each property (exterior + interior shots). Examples: "Minimalist hotel room, Kyoto" (zen aesthetic), "Downtown loft, London" (industrial-chic), "Beachfront villa, Bali" (tropical luxury).

**Value Prop Cards**: 
- Card 1 "The Flex": Mock Instagram profile UI showing "Luxury Hotel Owner" title
- Card 2 "The Yield": Animated upward trending graph (green line)
- Card 3 "The Squad": Connected avatar icons forming a network

**Meet Anna Scenes**: 
- Scene 1: Monochrome illustration, stressed professional at laptop
- Scene 2: Phone screen glowing green (Slyce app)
- Scene 3: Group illustration, 4 friends together
- Scene 4: Full-color lifestyle photo, balcony view of Barcelona hotel

**Join Us**: 
3D render of metallic "Slyce OG Member" card with holographic effects, rotating on Y-axis.

## Gen Z Content Tone
- Empowering, slightly rebellious
- Short punchy sentences
- Key phrases: "Gatekeeping is over", "Asset-backed. Vibe-checked", "Your landlord makes money while he sleeps. Now you do too"
- Minimal emoji use (💸, 🏠, 🔑 in tooltips only)
- Currency: Always € (Euro)