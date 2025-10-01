# Emby Research Notes
**Date:** October 1st, 2025

## Overview
Emby is a mature media server solution that provides a balance between open-source flexibility and professional polish. While originally open-source, it has evolved into a premium software solution with a free tier and paid Emby Premiere subscription.

## Current Pricing (2025)

### Emby Premiere Options
- **Monthly:** $4.99/month (recurring)
- **Yearly:** $54/year
- **Lifetime:** $119 (one-time purchase)

All licenses are for single household use with a 25-30 device limit.

### Market Context
- Plex raised prices dramatically in April 2025: Lifetime Pass jumped from $119.99 to $249.99 (108% increase)
- Plex now requires subscription even for basic remote streaming ($1.99/month minimum)
- This creates opportunity for Emby to capture users seeking alternatives

## Key Features and Advantages

### 1. Hardware Transcoding Performance
**Industry-Leading GPU Acceleration:**
- Supports Nvidia NVDEC & NVENC, Intel QuickSync, AMD AMF, and Linux VA API
- Can handle 20+ simultaneous streams with proper GPU
- Optimized for 4K HDR content downscaling
- Significantly faster than CPU-only transcoding
- Energy efficient - reduces power consumption and CPU wear

**Performance Benefits:**
- No buffering when streaming to devices requiring transcoding
- Smooth 4K playback across multiple devices
- Handles high-bitrate HEVC and other demanding formats efficiently

### 2. Platform Support
**Broader Compatibility Than Competitors:**
- Native packages for more platforms (especially on server side)
- Default packages for Synology NAS (Jellyfin requires Docker)
- Apps available for: Android TV, Apple TV, Google TV, Fire TV, Roku, LG Smart TV, Samsung Smart TV, Android, iOS, iPad, Android Auto, Apple CarPlay
- Nearly universal device support
- Easier installation process across platforms

### 3. Emby Premiere Features
**Unlocked with Subscription:**
- Mobile downloads for offline playback (Android, iOS, Windows)
- Live TV & DVR with series recording capabilities
- Hardware-accelerated transcoding
- Cloud sync and mobile sync
- Advanced backup and restore options
- Cinema Intros (trailers and custom intros before features)
- Cover Art plugin with 30+ styles
- Access to all premium Emby apps

### 4. Ease of Setup and Use
**Out-of-the-Box Experience:**
- Once installed, ready to go with optimized defaults
- Runs well on most hardware configurations
- Setting up TV series and movies requires minimal effort
- Less technical know-how required than Jellyfin
- Professional, polished interface

### 5. Recent Updates (2024)

**Version 4.9 Series (Current: v4.9.1.80, Sept 30, 2024):**
- Updated to .NET 8 framework
- Updated to SQLite 3.49.2
- Improved library scan performance
- Improved live TV guide refresh performance
- Enhanced database performance
- Support for viewing books (PDF, EPUB, MOBI, CBZ, FB2)
- New maintenance mode feature
- macOS support on all beta versions
- Updated FFmpeg with image extraction and OpenCL fixes

**Version 4.8 Series (February 2024):**
- Individual profile PINs (replacing old local network PIN system)
- Selective playlist sharing (private by default, can share with specific users)
- Read-only or edit access control for playlists
- Option to display episodes directly under series without season layer
- Library option to cache images in server data folder

## Stability and Reliability

### Strengths:
- Regular, consistent updates and maintenance
- Stable train versions available on platforms like TrueNAS
- Security is central to Emby's design philosophy
- HTTPS encryption support
- User control over access and permissions
- "Number one product for users who value privacy, customization, and reliability"

### Considerations:
- Some users report issues after major updates (typical of active development)
- Mixed community feedback on certain platform-specific implementations
- Generally stable but thorough testing recommended for production environments

## Support Structure

### Community Support:
- Active Emby Community forums
- Generally described as "great" by users
- Comprehensive documentation and wiki
- Social media presence (Twitter, Facebook, GitHub)

### Professional Support:
- Primarily community-based rather than direct professional support tiers
- Documentation extensive and well-maintained
- Mixed user experiences - some praise community help, others want direct support

## Unique Competitive Advantages

### 1. Balance of Free and Premium
- Core server software is free
- Basic streaming available without subscription (web browsers, some TV apps)
- Pay only for advanced features you need
- More affordable than Plex's new pricing model

### 2. Smart Home Integration
- Features not available in Jellyfin
- HDR tone mapping capabilities
- Advanced customization options

### 3. Plugin Ecosystem
- Catalog of plugins/add-ons for extended functionality
- Community-developed extensions
- Ability to customize and extend server capabilities

### 4. Performance and Optimization
- Optimized software that runs efficiently
- Better out-of-box performance than Jellyfin
- Less manual configuration needed for hardware acceleration

## Technical Requirements

**Minimum:**
- Dual-core processor
- 2GB RAM

**Optimal:**
- Quad-core CPU
- 8GB RAM

**Hardware Acceleration:**
- Nvidia GPUs from Kepler generation onwards (GeForce GT 630+)
- Intel QuickSync (Sandy Bridge and newer, excluding Pentium/Celeron)
- AMD Radeon (Southern Islands family and newer)

## Key Talking Points vs Jellyfin

### Where Emby Excels:
1. **Professional Polish:** More refined interface and user experience
2. **Platform Support:** Broader device compatibility, especially native packages
3. **Setup Simplicity:** Less technical expertise required
4. **Hardware Transcoding:** Industry-leading performance, easier to configure
5. **4K Support:** Better optimization for high-resolution content
6. **Active Development:** Well-funded, sustainable development model
7. **Smart Features:** HDR tone mapping, smart home integration, advanced DVR
8. **Ecosystem Maturity:** More polished apps across all platforms

### Addressing Jellyfin Advantages:
1. **Cost:** While Jellyfin is free, Emby offers more value at $4.99/month or $119 lifetime
2. **Open Source:** Emby provides source visibility while maintaining quality control
3. **Privacy:** Emby equally respects privacy with local-first architecture
4. **Support:** Active community comparable to Jellyfin, plus professional development team

## Market Position (2025)

Emby occupies the middle ground between Plex (now expensive, cloud-focused) and Jellyfin (free, community-driven). With Plex's recent price increases, Emby represents:
- Professional quality at reasonable price
- User control without corporate limitations
- Mature platform with proven stability
- Investment in ongoing development and features

## Conclusion for Advocacy

Emby delivers the best of both worlds: the control and privacy of self-hosted media servers with the polish and reliability of commercial software. At $119 for lifetime access (compared to Plex's $249.99), Emby provides exceptional value while offering superior hardware transcoding, broader platform support, and a more user-friendly experience than free alternatives like Jellyfin.
