# Stage 2 — Handheld, Laptop and Phone Environment

## 1. Purpose

Expand the existing phone-based working environment into a portable computing environment built around a handheld device, a laptop and the existing smartphone.

The objective is to establish the computing infrastructure required for more advanced development, research, documentation, production, automation and AI-assisted workflows.

Stage 2 builds upon Stage 1. It does not replace the phone or make professional camera equipment a prerequisite.

The Steam Deck provides the first dedicated computing capability in this stage. The laptop becomes the primary workstation when acquired. The phone remains an integrated mobile device.

## 2. Starting Environment

Stage 2 consists of:

- The existing smartphone from Stage 1.
- A Steam Deck OLED 1TB as the first dedicated computing device.
- A Linux laptop as the later primary workstation.
- Internet connectivity.
- The existing Action Plan repository.
- The software and development environment established during this stage.

The laptop joins the existing working environment rather than replacing it.

## 3. Computing Hardware

### Steam Deck

The first dedicated computing device introduced during Stage 2 is the Steam Deck OLED 1TB. Its equipment configuration and protective accessories are documented in:

`../NETRUNNING-GEAR/COMPUTING-HARDWARE/steam-deck.md`

The Steam Deck provides an affordable and immediately usable portable computing and gaming platform before acquisition of the primary laptop. It is an independent handheld device, not a replacement for the laptop.


### Primary Laptop

The selected laptop is documented in:

`../NETRUNNING-GEAR/COMPUTING-HARDWARE/primary-laptop.md`

Selected configuration:

- Manufacturer: ASUS.
- Product: ROG Zephyrus Duo (2026), GX651.
- Processor: Intel Core Ultra 9 386H.
- Memory: 64 GB LPDDR5X-8533, soldered.
- Storage: To be determined.
- Operating system: Linux.

Its intended responsibilities include:

- Software development.
- Linux system administration.
- Virtual machines and containers.
- Local AI and machine-learning workloads.
- Cybersecurity research and laboratory environments.
- Terminal-based workflows.
- Mobile workstation operations.
- Production and media-file management.

The equipment document remains the reference for the selected hardware configuration.

Actual acquisition, final revision, storage configuration and compatibility must be verified before treating the laptop as available.

### Input Devices

The planned input devices are documented in the relevant equipment records:

- ZSA Voyager ergonomic keyboard.
- Wacom Intuos Small drawing tablet.

These peripherals expand the workstation but are not prerequisites for beginning Stage 2.

### Power

The planned laptop power-bank configuration is documented separately:

`../NETRUNNING-GEAR/COMPUTING-HARDWARE/laptop-power-bank.md`

External power equipment should be introduced according to actual mobility and runtime requirements.

## 4. Operating System and System Environment

Linux is the operating-system requirement.

The intended system direction is ShapelessOS, developed around the user's modular Linux architecture and the relevant Guix, OSTree and LFS components.

The laptop environment should support:

- Reproducible and documented system configuration.
- Modular software management.
- Clearly separated system components.
- Development environments that can be maintained independently.
- Version-controlled configuration.
- Recovery and restoration procedures.
- A consistent command-line environment.

The exact installation, boot architecture, filesystem arrangement and system deployment procedure must be established and validated during implementation.

Do not assume that the complete operating system is ready merely because the laptop is available.

## 5. Development Environment

The laptop becomes the primary environment for software development and technical work.

The intended working environment includes:

### Command-Line Environment

- Shell and command-line utilities.
- Nushell.
- Starship.
- Zellij.
- Git.
- SSH and remote development tools where required.

### Editor and Documentation

- Emacs.
- Org mode for personal knowledge and configuration workflows.
- Org Babel for executable and documented configuration.
- Denote and Denote Explorer for knowledge organization.
- Markdown for Action Plan repository documents.

The Action Plan continues to use its existing Markdown structure. The use of Org mode in the personal Emacs environment does not change the repository's document format.

### Keyboard and Input Configuration

- Kanata for keyboard-layer configuration.
- Dvorak layout.
- Home-row modes.
- ZSA Voyager when acquired.

The workstation should remain usable through keyboard-driven workflows without requiring a mouse for ordinary development operations.

## 6. Repository and Filesystem Integration

The laptop becomes the primary environment for working directly with the Action Plan repository and other project files.

Establish:

- Local repository access.
- Git-based version control.
- Structured project directories.
- Reliable synchronization with remote repositories.
- Documentation editing.
- Source-code development.
- Backup and recovery procedures.

The filesystem remains the authoritative location for established project knowledge.

Important decisions, research and finalized work must be preserved in their appropriate files.

AI conversations must not become the only location where project information exists.

## 7. AI and Agent Integration

Stage 2 introduces a more capable environment for AI-assisted technical work.

The objective is to integrate AI assistance with the actual working environment rather than depend exclusively on a mobile chat interface.

Potential capabilities include:

- CLI-based AI workflows.
- AI-assisted repository investigation.
- File-aware development assistance.
- Code generation and review.
- Documentation development.
- Research automation.
- Multi-step technical tasks.
- Agent coordination.
- Local AI and machine-learning experimentation.
- Integration with development tools.

Implement these capabilities incrementally.

Each integration must have a defined responsibility, permissions and access boundaries.

AI tools must not silently overwrite established project files or make unapproved changes to the system.

## 8. Phone and Laptop Integration

The smartphone remains an independent and useful component of the environment.

### Phone Responsibilities

- Mobile communication.
- Field research and reference access.
- Recording photographs and video.
- Capturing audio.
- Mobile content production.
- Field observations and notes.
- Internet connectivity and tethering when needed.
- Access to services while away from the laptop.

### Laptop Responsibilities

- Main development environment.
- Repository and filesystem management.
- Advanced research and analysis.
- Documentation and configuration.
- Software development.
- AI-agent workflows.
- Media-file organization and editing.
- More advanced production tasks.

### Shared Workflows

Establish reliable ways to move information and files between devices.

These may include:

- Local network transfers.
- USB transfers.
- Secure remote access.
- Cloud services when appropriate.
- Repository synchronization.
- Direct capture followed by laptop-based processing.

Choose methods according to security, reliability and practical requirements.

The phone must remain useful independently when the laptop is unavailable.

## 9. Research and Knowledge Development

The expanded workstation should support more advanced research and knowledge-management workflows.

Activities include:

- Maintaining organized research documents.
- Managing references and source material.
- Connecting related subjects.
- Developing structured knowledge maps.
- Preserving research history.
- Automating repetitive research tasks where appropriate.
- Developing the netrunning research environment.

Research systems should remain modular and understandable.

Do not introduce automation before the underlying process and information structure are sufficiently established.

## 10. Content Production

Stage 2 expands production capabilities while preserving the independent production systems defined by SUBNET.

The laptop can support:

- More advanced video editing.
- Audio editing and processing.
- Image and graphic development.
- Script and document preparation.
- Research-intensive publications.
- Media organization and preservation.
- Production automation.

The existing phone remains available for direct recording and field capture.

Professional camera equipment is not required to enter Stage 2.

### Video Production

Follow the existing video architecture and workflow:

- `../1.BRAND/8.VIDEO/video-production-system.md`
- `../1.BRAND/8.VIDEO/video-production-workflow.md`

The laptop expands editing and post-production capabilities without changing the independence of video as a medium.

Continue producing and publishing with the equipment already available.

## 11. Data Management and Preservation

The expanded environment requires more deliberate file management.

Establish:

- A consistent project-file organization.
- Source-media organization.
- Backup procedures.
- Version control.
- Recovery procedures.
- Separation between original files and working copies.
- Preservation of approved publications and their source material.

Follow the shared production standards for asset management, delivery and preservation.

Do not treat synchronization as a replacement for backup.

## 12. Security and System Administration

The laptop introduces a broader computing environment and therefore additional security responsibilities.

Establish:

- System update procedures.
- Access control.
- Authentication and credential management.
- Disk and data protection where appropriate.
- Backup and recovery.
- Network security.
- Isolation for virtual machines and laboratory environments.
- Safe handling of development tools and external code.
- Documented system configuration.

Security research and laboratory activities must remain appropriately separated from the everyday production environment.

## 13. Development Priorities

1. Acquire and configure the Steam Deck OLED 1TB with its protective accessories.
2. Configure the Steam Deck for immediate portable use.
3. Acquire and validate the selected ASUS laptop configuration.
4. Establish the Linux operating environment.
5. Build the initial ShapelessOS configuration.
6. Establish the command-line environment.
7. Configure Emacs and the documentation environment.
8. Establish Git and repository workflows.
9. Integrate the existing phone with the laptop.
10. Establish reliable file transfer and backup procedures.
11. Introduce AI-assisted development and research workflows.
12. Expand media editing and production capabilities.
13. Test the complete working environment through actual projects.
14. Document remaining limitations and requirements.

These priorities should be adjusted according to dependencies and actual hardware availability.

## 14. Explicit Boundaries

Stage 2 does not require:

- Replacing the existing smartphone.
- Selecting or purchasing a new phone.
- Migrating to GrapheneOS.
- Establishing an intermediate mobile CLI-agent stage.
- Acquiring the Stage 3 professional camera system.
- Acquiring a complete studio.
- Completing every planned AI integration before working.
- Building every automation system before publishing.

The laptop should expand practical capabilities without becoming another reason to postpone production.

## 15. Completion Criteria

- [ ] The Steam Deck OLED 1TB has been acquired and configured.
- [ ] Its protective accessories have been installed and validated.
- [ ] The selected laptop configuration has been acquired and validated.
- [ ] A functional Linux environment is established.
- [ ] The initial ShapelessOS configuration is documented and operational.
- [ ] The command-line environment is usable.
- [ ] Emacs and the documentation environment are operational.
- [ ] Git and repository workflows operate from the laptop.
- [ ] The existing phone and laptop work together.
- [ ] Files can be transferred and preserved reliably.
- [ ] Backup and recovery procedures have been tested.
- [ ] AI-assisted development and research workflows are operational.
- [ ] The environment supports actual software development and technical work.
- [ ] Media can be organized and processed using the expanded environment.
- [ ] Actual projects have been completed using the expanded environment.
- [ ] Remaining limitations and Stage 3 requirements are documented.

Completion is determined by demonstrated capability, not by installing a particular number of applications or producing documentation alone.

## 16. Transition to Stage 3

Stage 3 expands the production environment with dedicated professional recording equipment.

The planned direction includes:

- GoPro MISSION 1 PRO ILS camera system.
- Micro Four Thirds lens system.
- Smart glasses used as a teleprompter.

These components introduce a dedicated production capability beyond the phone-based recording environment.

Their equipment specifications, compatibility, accessories and configuration remain documented in their appropriate equipment categories.

Stage 3 should build upon the research, development, file-management and production capabilities established in Stage 2.

## 17. Core Principle

**Introduce the Steam Deck as the first dedicated computing device. Add the laptop as the primary workstation. Keep the existing phone integrated into the environment. Build the computing, development and AI environment around actual projects. Expand production capabilities without making future equipment a prerequisite for current work.**
