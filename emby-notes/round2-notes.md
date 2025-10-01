# Emby Round 2 Rebuttal - Analysis Notes

## Jellyfin's Key Claims to Address:

1. **"Beacon of freedom" and open-source philosophy**
   - Jellyfin emerged from Emby 3.5.2 in 2017
   - Claims #1 ranking on Slant vs Emby at #5
   - Positioned as carrying forward "original vision"

2. **"Free forever" model**
   - Claims donations were halted due to excess support
   - No paywalls or premium tiers
   - All features available to all users

3. **Privacy and transparency arguments**
   - No tracking, no phone-home features
   - Complete codebase transparency on GitHub
   - All official apps completely free

4. **Development velocity claims**
   - Version 10.10.0 with "groundbreaking features"
   - 100x performance improvements claimed
   - Version 10.11.0 "on track for April 2025"
   - "Revitalized clients" dormant for 5 years

## Counter-Arguments & Evidence:

### Reality Check on 10.11.0 Release:
- **Severe performance degradation**: RC4 upgrade caused 10+ minute waits for library browsing
- **Startup delays**: RC1 caused 6-12 minute startup delays scanning media
- **Crash issues**: RC1 upgrades causing crashes requiring multiple attempts
- **Critical bugs**: RC7 had library-breaking bug requiring emergency RC8
- **Missed timeline**: Target was "end of April 2025" but still in RC phase in October 2025

### Hardware Acceleration Reality:
- **NVIDIA issues**: Random GPU access loss in containers, artificial session limits, P104-100 transcoding failures
- **Intel issues**: Gen 11 platform quirks, kernel 5.15 regression, mandatory Resizable-BAR for ARC B-series
- **HDR problems**: Green/blue screen issues with tone-mapping, CPU-only tone-mapping crushing even Ryzen 9 5950X
- **Platform limitations**: Raspberry Pi support never reached maturity, most SBCs too slow

### Recent Stability Issues (2025):
- **Server crashes**: Version 10.11 RC5/RC6 shutting down randomly every 5 minutes to 1 hour
- **Playback stutters**: Transcoding causing stutters and unexpected stream mode switches
- **Performance degradation**: Large playing queues causing thread pool starvation
- **Load times**: Season folders exponentially worse with many series, particularly on 10.11.0

### The "Revitalized Clients" Reality:
- Celebrating bringing back clients "dormant for 5 years" actually proves Emby's point
- Sustainable funding = continuous maintenance, no dormant periods
- Community passion can't guarantee consistent support

### Platform Support Reality:
- Synology: Emby has default packages; Jellyfin requires Docker workarounds
- Community package limitations make updates difficult, users "starting fresh due to complexity"
- "Support for Jellyfin is getting better but it's just not quite there yet" - 2025 comparison

## Key Rebuttal Points:

1. **Ideology vs. Reality**: Rankings don't matter when your server crashes every hour
2. **"Free Forever" has hidden costs**: Time spent troubleshooting, broken updates, missing features
3. **Development velocity**: Shipping broken RCs for 6 months isn't velocity, it's instability
4. **Professional accountability**: Paying customers fund reliable engineering vs. volunteer passion that can't guarantee stability
5. **Hardware transcoding**: Jellyfin's complexity and bugs vs. Emby's "just works" approach
