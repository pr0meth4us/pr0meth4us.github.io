# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed
- CV: added the current role at Techo Startup Center (Nov 2025 - Present).
- Shortened the copy on the home, projects, papers, archive and CV pages, and gave every page its own link preview text.
- Projects: added Lexicon and Centlo screenshots, renamed Savvify to Centlo, removed outdated hosting details and the "LIVE" badges.
- Papers: the Singapore chapter now links to the Wayback Machine copy because the RUPP link is dead.
- Fixed the misspelled name in page titles, the footer year, and a script syntax error on the home page.
- Added cache buster (`?v=2`) to `config.js` script tag across all HTML files to ensure clients fetch the latest `isEmployed` mode setting.
- Deactivated `isEmployed` mode in `assets/js/config.js` to deploy the portfolio mode.

### Added
- Added local profile image `assets/images/profile.png` and updated references in `index.html` and `about/index.html`.
- Added `.github/workflows/deploy.yaml` to deploy the static employed status page to GitHub Pages.

### Fixed
- Fixed missing `config.js` script tag in all subpage HTML headers, enabling the `isEmployed` mode redirect and CRT terminal style on direct subpage navigation.
- Removed "The 404 Project" from the coding projects view and adjusted the Savvify panel grid layout.

### Changed
- Activated `isEmployed` mode in `assets/js/config.js` to enable the CRT terminal status screen on the main landing page.
- Implemented the CRT terminal employed mode directly on all subpages (About, Projects, Papers, Archive, CV, Contact) and kept the top navigation bar fully visible and functional in employed mode (styled with a green retro-terminal theme).

### Removed
- Removed "Rachana WordPress", "Form Generator", "Grouper", "Mnemosyne", and "Chat Message Analyzer" from the coding projects list in `projects.html` and `projects/index.html`.
