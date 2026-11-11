
# Community AI Platform – Design System Specification

**Status:** APPROVED  
**Design Direction:** Apple-inspired Hybrid Design  
**Information Density:** Balanced  
**Appearance:** Adaptive Light / Dark Mode

---

## 1. Design Philosophy

The Community AI Platform uses an Apple-inspired design language combined with an original, futuristic visual identity.

The design combines:

- Apple's visual clarity and intuitive interaction patterns.
- Carefully selected Liquid Glass-inspired materials.
- Modern AI-oriented visual elements.
- Minimalist and elegant interface structures.
- Professional tools for advanced users.
- Consistent experiences across iPhone, iPad, Mac and desktop.

Core principle:

Content and functionality must remain the primary focus. Visual effects must support usability rather than compete with content.

The platform must not imitate Android Material Design or directly copy Apple's proprietary interfaces.

## 2. Visual Design Language

### 2.1 Colors

Initial design palette:

| Token | Color | Purpose |
|---|---|---|
| Deep Dark | #101116 | Dark backgrounds |
| Surface Dark | #222631 | Dark surfaces |
| Light Background | #F4F5F8 | Light backgrounds |
| White | #FFFFFF | Cards and surfaces |
| Primary Accent | #819AFF | Primary actions |
| AI Accent | #9C8AFF | AI-related elements |
| Success | #36B889 | Successful states |
| Warning | #E6A34B | Warnings |
| Error | #E35D68 | Error states |

Colors must be implemented through centralized design tokens.

Final contrast values must comply with accessibility requirements.

### 2.2 Typography

- Prefer native system typography.
- Use SF Pro on supported Apple platforms.
- Use suitable system font fallbacks on other platforms.
- Establish consistent typography scales.
- Distinguish headings, body text, labels and metadata.
- Prioritize readability over decorative typography.

### 2.3 Shapes and Materials

- Rounded corners.
- Subtle shadows and depth.
- Carefully selected translucent surfaces.
- Liquid Glass-inspired navigation and controls.
- Consistent spacing and component dimensions.
- Minimal unnecessary borders.

Liquid Glass effects must never compromise readability or performance.

### 2.4 Animation and Motion

- Smooth transitions.
- Subtle interaction feedback.
- Consistent navigation animations.
- Appropriate loading animations.
- Reduced motion support.
- Respect the operating system's reduced-motion preferences.

Animations must not unnecessarily consume resources or delay interactions.

## 3. Responsive Navigation

The navigation system must adapt to the available device and screen size.

### iPhone

- Floating bottom navigation.
- Touch-friendly controls.
- Compact content layouts.
- Native-feeling transitions.

### iPad

- Adaptive sidebar.
- Contextual navigation.
- Multi-column content layouts.
- Flexible workspace organization.

### Mac

- Persistent sidebar.
- Toolbar navigation.
- Keyboard shortcuts.
- Multi-panel workspace layouts.

### Desktop and Web

- Responsive sidebar.
- Main content area.
- Optional contextual panels.
- Flexible workspace dimensions.

## 4. Main Application Navigation

The primary application sections are:

1. Home – Social Network.
2. Explore – Media Explorer and Universal Search.
3. Create – AI Media Studio.
4. AI Lab – AI models, assistants and workflows.
5. Profile – User account and personal settings.

Additional tools and sections must be accessible through contextual navigation.

Navigation must remain consistent across the platform.

## 5. Module-Specific Design

### 5.1 Social Network

- Media-oriented feeds.
- Posts, images, videos and audio.
- Stories and short-form videos.
- User profiles.
- Communities and groups.
- Messaging and notifications.
- Likes, comments and reactions.

The interface must prioritize media presentation and readable content.

### 5.2 Media Explorer

- Large media previews.
- Grid, gallery and list views.
- Advanced filters.
- Reverse image search.
- Similarity search.
- Technical quality information.
- Collections and saved searches.
- Metadata and licensing information.

Search and filtering controls must remain easy to access.

### 5.3 AI Media Studio

- Image generation and editing.
- Video generation and editing.
- Audio processing.
- Text tools.
- Media conversion.
- Workflow controls.
- Processing history.
- Model and provider selection.

Professional functionality must remain accessible without overwhelming beginners.

### 5.4 AI Lab

- AI model management.
- Capability Registry.
- Personal AI assistants.
- Workflow builder.
- Dataset management.
- Trend Intelligence.
- Recommendation configuration.
- AI evaluation and analytics.
- Plugin and integration management.

Expert information must be organized into clearly separated sections.

## 6. Shared Component Library

All platform modules must use a common design system.

Required shared components:

- Buttons and action menus.
- Search fields.
- Filter controls.
- Cards.
- Media previews.
- Navigation elements.
- Sidebars.
- Dialogs and popovers.
- Tabs and segmented controls.
- Notifications.
- Progress indicators.
- Data visualizations.
- AI status indicators.
- Permission and privacy notices.

Components must support both Light and Dark Mode.

All interactive components must provide appropriate keyboard, pointer and touch interaction.

## 7. Technology Stack

Initial frontend design stack:

| Area | Technology |
|---|---|
| Frontend | Next.js |
| UI Framework | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Component Foundation | shadcn/ui |
| Animations | Motion |
| Icons | Lucide and suitable platform-native symbols |
| Design Tokens | CSS Variables |
| Native iOS Extension | SwiftUI, later |
| Mobile Web | Responsive PWA |

Components must be adapted to the platform's own design identity.

Technology choices remain subject to license, maintenance, compatibility and cost verification.

## 8. Design Tokens

Create centralized design tokens for:

- Colors.
- Typography.
- Spacing.
- Border radii.
- Shadows.
- Transparency.
- Blur effects.
- Animation durations.
- Breakpoints.
- Component dimensions.
- Layering and z-index.

Tokens must support adaptive themes and consistent styling.

Avoid hardcoded visual values across individual modules.

## 9. Adaptive Appearance

The platform must support:

- Light Mode.
- Dark Mode.
- Automatic system appearance detection.
- Optional manual appearance selection.
- Consistent theme persistence.
- Correct contrast in both modes.

Theme changes must not require application reloads.

## 10. Accessibility

Target WCAG 2.2 AA.

Requirements:

- Sufficient color contrast.
- Keyboard navigation.
- Screen reader compatibility.
- Visible focus indicators.
- Accessible labels.
- Appropriate touch target sizes.
- Reduced motion support.
- Clear error and status messages.

Accessibility must be considered during component development, not added afterward.

## 11. Performance Requirements

- Efficient component rendering.
- Lazy loading.
- Optimized media previews.
- Responsive image delivery.
- Minimal unnecessary animations.
- Code splitting.
- Avoid excessive blur and transparency effects.
- Support lower-powered devices.
- Avoid unnecessary dependencies.

Visual quality must not compromise application performance.

## 12. Design Quality Rules

1. No typical Android Material Design appearance.
2. No direct copying of Apple's proprietary interfaces.
3. Consistent components and design tokens.
4. Adaptive layouts for all supported screen sizes.
5. Automatic Light and Dark Mode.
6. Accessibility as a development requirement.
7. Controlled use of Liquid Glass-inspired effects.
8. Balanced information density.
9. Progressive disclosure for advanced functionality.
10. Independent Community AI Platform brand identity.

## 13. Design Approval and Implementation

This specification defines the approved visual direction for the Community AI Platform.

All future interface components and modules must follow this design system.

Before implementation:

- Establish reusable design tokens.
- Build the shared component library.
- Test responsive layouts.
- Test Light and Dark Mode.
- Validate accessibility.
- Measure rendering performance.

Any major deviation from this specification must be documented and reviewed.

## 14. Future Extensions

Potential future design capabilities:

- Customizable workspaces.
- User-selectable accent colors.
- Advanced dashboard layouts.
- Personal widget collections.
- Expert interface mode.
- Native iOS and iPadOS components.
- Native macOS integration.
- Advanced motion and interaction systems.

These extensions must preserve the core design philosophy.
