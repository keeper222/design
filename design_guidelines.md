# Cybersecurity Learning Platform - Design Guidelines

## Design Approach

**Reference-Based Approach**: Drawing inspiration from modern EdTech platforms (Duolingo's gamification + Linear's refined UI + Stripe's sophisticated animations) combined with cybersecurity aesthetics. This creates a human-crafted, engaging experience that feels premium and interactive.

## Core Design Elements

### Typography
- **Primary Font**: Inter or DM Sans (Google Fonts) - clean, modern sans-serif
- **Display/Headers**: Space Grotesk - technical yet approachable feel
- **Hierarchy**: 
  - Hero Headlines: 3xl to 6xl, bold (700)
  - Section Headers: 2xl to 4xl, semibold (600)
  - Room Titles: xl to 2xl, medium (500)
  - Body Text: base to lg, regular (400)
  - Labels/Tags: sm to base, medium (500)

### Layout System
**Spacing Units**: Consistently use Tailwind units of 3, 4, 6, 8, 12, 16, 20 for rhythm
- Section padding: py-16 to py-24 (mobile: py-12)
- Card spacing: gap-6 to gap-8
- Component internal: p-6 to p-8
- Micro-spacing: gap-3 to gap-4

### Component Library

**Hero Section**
- Full viewport height with animated 3D shield/lock graphic
- Large headline with staggered text reveal animation
- Subtitle with fade-in delay
- Two prominent CTAs (Start Learning + Explore Rooms) with glow effects
- Floating particle background with subtle motion

**Interactive Room Cards**
- Grid layout: 1 column mobile, 2-3 columns desktop
- Card design: Elevated with subtle border, rounded corners (rounded-2xl)
- Hover state: Lift transform (translateY), enhanced shadow, scale(1.02)
- Content structure:
  - Icon/graphic at top (shield, lock, network icons)
  - Room title with difficulty badge
  - Brief description (2-3 lines)
  - Skill tags row (pill-shaped, small)
  - Progress bar if applicable
  - "Enter Room" CTA at bottom

**Defense vs Offense Track Selection**
- Split screen layout on desktop, stacked on mobile
- Each track as large clickable card with:
  - Distinct icon/graphic (shield vs sword metaphor)
  - Track name and tagline
  - 3-4 key learning points
  - Animated border glow on hover
  - Click expands to show full room list with slide animation

**Individual Room Page**
- Breadcrumb navigation at top
- Hero banner with room-specific graphic
- Info grid: Difficulty, Duration, Skills, Prerequisites
- Challenge cards in masonry or grid layout
- Each challenge: Number badge, title, description, "Start Challenge" button
- Sidebar with progress tracker and related rooms

**Navigation**
- Desktop: Horizontal nav with logo, main links, user profile/avatar
- Mobile: Hamburger menu with slide-in drawer animation
- Sticky header with backdrop blur on scroll
- Active state: Underline indicator with smooth transition

**Animations Strategy**
- Page load: Staggered fade-in-up for hero elements (0.1s delay each)
- Card reveals: Intersection observer triggering fade-in-up when scrolling into view
- Hover animations: Smooth 200-300ms transitions for lift, glow, scale
- Track selection: Slide and fade transitions between views
- Button clicks: Subtle scale-down then bounce-back (95% to 100%)
- NO distracting continuous animations - only on interaction or scroll triggers

### Mobile-First Responsive Behavior
- Stack all multi-column layouts to single column below md breakpoint
- Touch-optimized: Larger tap targets (min 44px), increased spacing
- Hamburger menu with smooth slide-in drawer
- Room cards: Full width with adjusted padding
- Hero: Reduce text sizes, stack CTAs vertically
- Defense/Offense tracks: Full-width cards with vertical scroll

## Images

**Hero Section**: 
- Large abstract cybersecurity graphic (3D shield, network nodes, or lock mechanism)
- Style: Modern, slightly glowing, tech aesthetic with depth
- Placement: Right side on desktop (60% width), above content on mobile
- Treatment: Semi-transparent, blurred edges blending with background

**Room Cards**:
- Small icon graphics per room (256x256px)
- Style: Line art or minimal illustrations, consistent set
- Categories: Network defense, cryptography, penetration testing, etc.

**Track Selection**:
- Defense track: Shield/fortress illustration
- Offense track: Targeting/penetration illustration
- Style: Bold, modern, slightly abstract

## Visual Distinction Strategy

**NOT Using**:
- Generic centered hero layouts
- Standard three-column grids everywhere
- Common card shadows (using custom glow effects instead)
- Traditional navigation bars (using refined, minimal approach)

**Creating Uniqueness**:
- Asymmetric room card layouts with varied sizes for featured rooms
- Diagonal section dividers between major content areas
- Mixed content densities: Dense info grids vs spacious hero sections
- Custom progress visualizations (circular progress, animated bars)
- Layered depth: Foreground cards over subtle background patterns
- Interactive state changes beyond simple hover (multi-step reveals)

This design creates a sophisticated, engaging platform that feels professionally crafted with clear cybersecurity theming while maintaining educational approachability.