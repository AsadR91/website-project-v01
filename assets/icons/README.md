# Icon Assets

This directory contains icon assets for the Roboshop website.

## Current Icons

The website uses inline SVG icons for optimal performance and customization:

- **Logo Icon**: Geometric robot/tech symbol
- **Search Icon**: Magnifying glass for search functionality
- **Star Icons**: Rating stars for testimonials
- **Social Icons**: Twitter, Instagram, Facebook
- **Action Icons**: Like, reply, and other interactive elements

## Icon Specifications

### Logo Icon
- **Size**: 24x24px (scalable)
- **Color**: Primary purple (#7317cf)
- **Style**: Geometric, modern
- **Usage**: Header branding

### Social Icons
- **Size**: 24x24px (scalable)
- **Color**: Gray with hover states
- **Style**: Platform-specific designs
- **Usage**: Footer social links

### Rating Stars
- **Size**: 20x20px (scalable)
- **Color**: Primary purple (#7317cf)
- **Style**: Filled and outline variants
- **Usage**: Testimonial ratings

## Customization

### Changing Colors
Icons use `currentColor` for easy theming:
```html
<svg fill="currentColor" ...>
```

### Adding New Icons
1. Create SVG with proper viewBox
2. Use `currentColor` for fill
3. Add appropriate ARIA labels
4. Test accessibility with screen readers

## Accessibility

All icons include:
- **ARIA labels** for screen readers
- **Focus states** for keyboard navigation
- **Semantic meaning** through proper usage
- **Alternative text** where needed

## Performance

- **Inline SVG** for faster loading
- **Optimized paths** for smaller file sizes
- **Scalable vectors** for all screen densities
- **No external dependencies** for icons

## License

Icons are either custom created or from open source icon sets with appropriate licensing.