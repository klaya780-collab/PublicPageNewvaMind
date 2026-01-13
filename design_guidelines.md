# NewvaMind Design Guidelines

## Design Approach
**Reference-Based Approach** drawing from modern EdTech leaders (Duolingo's engagement, Khan Academy's clarity) combined with contemporary SaaS aesthetics (Linear's precision, Notion's approachability). The design must feel innovative yet trustworthy, reflecting AI-powered education while remaining accessible.

## Core Design Principles
1. **AI-Forward Clarity**: Modern, tech-savvy aesthetic that showcases AI capabilities without overwhelming users
2. **Educational Warmth**: Approachable, friendly interface that encourages learning exploration
3. **Progressive Disclosure**: Information revealed strategically to maintain engagement without cognitive overload

## Typography System
- **Primary Font**: Inter or DM Sans (clean, modern, excellent readability)
- **Display Font**: Same as primary but bolder weights (keep consistency)
- **Headings**: 
  - Hero H1: text-5xl lg:text-7xl font-bold
  - Section H2: text-4xl lg:text-5xl font-bold
  - Card H3: text-2xl lg:text-3xl font-semibold
  - Body H4: text-xl font-semibold
- **Body Text**: text-base lg:text-lg, leading-relaxed for comfortable reading
- **UI Elements**: text-sm to text-base, font-medium for labels

## Layout System
**Spacing Primitives**: Use Tailwind units of 4, 6, 8, 12, 16, 20, 24, 32 for consistent rhythm
- Section padding: py-16 md:py-24 lg:py-32
- Card padding: p-6 lg:p-8
- Component gaps: gap-6 lg:gap-8 for grids, gap-4 for tight groupings
- Container: max-w-7xl mx-auto px-4 lg:px-8

## Public Pages Structure

### Home (Landing Page)
**Hero Section** (80vh):
- Large hero image: AI/technology-themed visual or abstract learning imagery (full-width background)
- Centered content overlay with backdrop-blur on button container
- Headline + subheadline + primary CTA
- Optional: Small trust indicator below (e.g., "Join 10,000+ learners")

**How It Works** (py-20):
- 4-column grid (grid-cols-1 md:grid-cols-2 lg:grid-cols-4)
- Icon + title + description cards with subtle borders
- Illustrations/icons for: AI Avatar, Exercises, Learning Path, Progress

**Key Features** (py-24, bg-subtle):
- Alternating 2-column layout (image-text, text-image pattern)
- 4-5 features showcased with screenshots or illustrations
- Each feature: Large heading, 2-3 benefit bullets, supporting visual

**Showcase Section** (py-20):
- Demo video or animated GIF of avatar in action (centered, large)
- Caption explaining the interaction
- Secondary CTA: "See it in action"

**Footer CTA** (py-16):
- Centered, prominent final call-to-action
- Contrasting background treatment
- Button + supporting text

### Features Page
- Hero: Concise intro (40vh) with feature overview image
- **6-8 Feature Blocks** using card grid (2-column on desktop):
  - Each card: Icon, heading, 3-4 bullet points, optional illustration
  - Icons from Heroicons (outline style)
- Staggered layouts to create visual interest
- Include "Coming Soon" badges for voice interaction features

### Pricing Page
- Hero: Simple headline + subheadline (30vh)
- **3-Column Pricing Cards** (grid-cols-1 md:grid-cols-3):
  - Card elevation differentiation (Pro plan slightly elevated/highlighted)
  - Each card: Plan name, price, feature list with checkmarks, CTA button
  - Feature comparison table below cards (optional, if space allows)
- FAQ section at bottom (2-column on desktop)

### About Page
- Hero: Mission statement with team photo or office visual (60vh)
- **Story Section**: Single-column prose (max-w-3xl, centered)
- **Vision Section**: 2-column split (text + supporting visual)
- **Why AI Section**: 3-column grid of benefits (icon cards)
- **Differentiators**: 2-column feature list with icons
- Team section (if applicable): 3-4 column grid with photos + bios

### Blog
- **Grid Layout**: 3-column on desktop (grid-cols-1 md:grid-cols-2 lg:grid-cols-3)
- Featured post: Full-width card at top
- Category filters: Horizontal pill buttons
- Each post card: Featured image, category tag, title, excerpt, read time, author

### Login/Register
- **Split Screen Layout** (50/50 on desktop):
  - Left: Form (centered, max-w-md)
  - Right: Brand visual or testimonial/benefit highlights
- Form elements: Generous padding, clear labels, text-base inputs
- Minimal distractions, focus on conversion

## Dashboard/App Interface

### Main Dashboard
- **Sidebar Navigation** (w-64, fixed):
  - Logo at top
  - Main nav items with icons
  - User profile at bottom
- **Content Area**: 
  - Stats cards in grid (grid-cols-3, showing completed lessons, streak, points)
  - Recent lessons list
  - Continue learning CTA card

### Lesson Viewer
- **Clean Reading Layout**:
  - Max-w-4xl centered content
  - Avatar interface as floating element (bottom-right or sidebar)
  - Progress bar at top (sticky)
  - Theory content in prose format
  - Exercise cards with clear separation

### Avatar Interface
- **Prominent Placement**: 
  - Fixed position widget or expandable panel
  - Avatar visual (illustration or 3D render)
  - Speech bubble for AI responses
  - Input field for questions
  - Microphone icon (disabled/coming soon state)

## Component Library

### Cards
- Border: border border-gray-200
- Rounded: rounded-xl
- Shadow: shadow-sm, hover:shadow-md transition
- Padding: p-6 lg:p-8

### Buttons
- Primary: Large, rounded-lg, px-8 py-3, text-base font-semibold
- Secondary: Outline style, same sizing
- Icon buttons: Square, p-3, rounded-lg

### Form Inputs
- Height: h-12
- Padding: px-4
- Border: border-2, rounded-lg
- Focus: ring-2 ring-offset-2 (no color specified)

### Navigation
- Top nav: Sticky, backdrop-blur-md, border-bottom
- Links: text-sm lg:text-base font-medium, hover:underline decoration-2 underline-offset-4

## Images

### Required Images:
1. **Hero Image (Home)**: Wide abstract visualization of AI/learning - neural networks, futuristic classroom, or diverse students with technology (2400x1200px minimum)
2. **Feature Visuals**: 4-5 product screenshots or illustrations showing avatar interface, lesson view, analytics dashboard, quiz interface
3. **Showcase Demo**: Video or animated GIF of avatar interaction (16:9 ratio, centered)
4. **About Page Hero**: Team photo or inspiring educational environment (1920x1080px)
5. **Pricing Background**: Subtle abstract pattern or gradient (if needed for visual interest)
6. **Blog Featured Images**: Category-relevant imagery for each post (1200x630px)

### Image Treatment:
- Hero images: Full-width, object-cover, with overlay gradient for text legibility
- Feature images: Rounded corners (rounded-xl), subtle shadow
- Blog images: Aspect ratio 16:9, object-cover in cards

## Accessibility
- All interactive elements: Clear focus states (ring-2)
- Form labels: Always visible, text-sm font-medium
- Icon-only buttons: aria-label attributes
- Sufficient contrast ratios throughout
- Keyboard navigation support for all features

## Animation Philosophy
**Minimal and Purposeful**:
- Hover transitions: duration-200
- Page transitions: Fade in content, no dramatic effects
- Loading states: Simple spinners, no skeleton screens unless content is complex
- Avatar interactions: Subtle entrance/exit (fade + slight scale)
- NO scroll-triggered animations, parallax, or page-wide effects