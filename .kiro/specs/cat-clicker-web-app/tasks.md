# Implementation Plan: Cat Clicker Web App

## Overview

This plan implements a single-page web application where users can click a minimalist cat to trigger delightful random reactions. The implementation uses HTML5, Tailwind CSS (via CDN), and Vanilla JavaScript with a soft glassmorphism aesthetic. The application is organized into modular JavaScript classes for maintainability and testability.

## Tasks

- [x] 1. Set up project structure and HTML foundation
  - Create index.html with semantic HTML5 structure
  - Add Tailwind CSS CDN link and custom font (Quicksand or Varela Round)
  - Define custom Tailwind configuration for wiggle and fade-in animations
  - Create basic DOM structure: cat element, pet counter, overlay containers
  - Apply glassmorphism styling: pastel gradient background (#FFDEE9 to #B5FFFC), bg-white/30, backdrop-blur-lg, rounded borders
  - Ensure cat element uses aspect-square utility and is centered with Flexbox
  - _Requirements: 1.1, 1.3, 1.4, 2.1, 2.2, 2.3, 2.4, 2.5, 9.1, 9.5, 10.1, 10.2, 11.2, 11.5_

- [ ] 2. Implement PetCounter class
  - [-] 2.1 Create PetCounter class with state management
    - Implement constructor to initialize count at 0
    - Implement increment() method to increase count by 1
    - Implement getCount() method to return current count
    - Implement updateDisplay() method to update DOM with format "Total Pets: [number] ✨"
    - Implement reset() method for testing purposes
    - _Requirements: 9.2, 9.3, 9.4_

  - [ ]* 2.2 Write property test for PetCounter increment
    - **Property 2: Pet Counter Increment**
    - **Validates: Requirements 3.6**
    - Test that for any initial count value, increment increases count by exactly 1

  - [ ]* 2.3 Write property test for counter display format
    - **Property 7: Counter Display Format**
    - **Validates: Requirements 9.2**
    - Test that for any count value n, display shows "Total Pets: n ✨"

  - [ ]* 2.4 Write unit tests for PetCounter
    - Test counter initializes at 0
    - Test updateDisplay() updates DOM correctly
    - Test reset() returns count to 0
    - _Requirements: 9.4_

- [ ] 3. Implement AudioPlayer class
  - [~] 3.1 Create AudioPlayer class with audio management
    - Implement constructor to initialize audio objects Map and state
    - Create Audio objects for pet.mp3, purr.mp3, zoom.mp3
    - Implement preloadAudio() method with try-catch error handling
    - Implement playSound(soundName) method with null checks and error handling
    - Implement playLoopingSound(soundName, duration) method for purr effect
    - Implement stopAll() method to stop currently playing sounds
    - _Requirements: 8.1, 8.2, 8.3, 8.4_

  - [ ]* 3.2 Write property test for audio error resilience
    - **Property 9: Audio Error Resilience**
    - **Validates: Requirements 8.4**
    - Test that for any audio file load failure, application continues without errors

  - [ ]* 3.3 Write unit tests for AudioPlayer
    - Test preloadAudio() handles load failures gracefully
    - Test playSound() checks audio readyState before playing
    - Test playLoopingSound() stops after specified duration
    - Mock HTMLAudioElement for consistent testing
    - _Requirements: 8.4_

- [ ] 4. Implement AnimationController class
  - [~] 4.1 Create AnimationController class with animation management
    - Implement constructor to initialize animation state
    - Implement applyAnimation(element, animationType, duration) method
    - Implement clearAnimations() method to remove active animations and cleanup DOM
    - Implement showTextOverlay(text, duration) method with fade-out effect
    - Implement showEmojiEffect(emoji, position) method for Zzz and speed-line emojis
    - Add animation cleanup logic to prevent stacking animations
    - _Requirements: 4.1, 4.2, 4.4, 5.1, 6.1, 6.2, 6.3, 6.5, 7.1, 7.2, 7.5_

  - [ ]* 4.2 Write property test for reaction animation application
    - **Property 3: Reaction Animation Application**
    - **Validates: Requirements 4.1, 5.1, 6.1, 6.2, 7.1**
    - Test that for any reaction type, correct animation is applied to Cat_Element

  - [ ]* 4.3 Write property test for reaction visual effects
    - **Property 5: Reaction Visual Effects**
    - **Validates: Requirements 4.2, 6.3, 7.2**
    - Test that for any reaction with visual effects, correct effect is displayed in DOM

  - [ ]* 4.4 Write unit tests for AnimationController
    - Test applyAnimation() adds correct CSS classes
    - Test clearAnimations() removes all active animations
    - Test showTextOverlay() creates and removes overlay element
    - Test showEmojiEffect() creates emoji elements at correct positions
    - _Requirements: 4.1, 4.2, 6.3, 7.2_

- [~] 5. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement ReactionEngine class
  - [~] 6.1 Create ReactionEngine class with reaction logic
    - Implement constructor to initialize dependencies (AnimationController, AudioPlayer)
    - Implement selectReaction() method with random number generation (1-100)
    - Implement selectReactionFromNumber(num) helper for testing
    - Map random ranges to reactions: 1-40 Happy, 41-70 Purring, 71-90 Sleeping, 91-100 Zoomies
    - Implement executeReaction(reactionType) method to coordinate animation and audio
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ]* 6.2 Write property test for reaction selection mapping
    - **Property 1: Reaction Selection Mapping**
    - **Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**
    - Test that for any random number 1-100, correct reaction is selected per defined ranges

  - [ ]* 6.3 Write unit tests for ReactionEngine
    - Test selectReaction() returns valid reaction type
    - Test selectReactionFromNumber() maps ranges correctly
    - Test executeReaction() calls AnimationController and AudioPlayer
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 7. Implement reaction-specific behaviors
  - [~] 7.1 Implement Happy reaction
    - Apply animate-bounce animation to Cat_Element
    - Display text overlay "YAY! 😊 (+5 Aura)" for 1+ seconds
    - Play petting sound effect
    - _Requirements: 4.1, 4.2, 4.3, 4.4_

  - [~] 7.2 Implement Purring reaction
    - Apply animate-pulse animation to Cat_Element
    - Play purr sound effect looping for 2 seconds
    - Play petting sound effect
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [~] 7.3 Implement Sleeping reaction
    - Apply scale-90 and rotate-6 transforms to Cat_Element
    - Display "Zzz..." emojis fading in above Cat_Element over 0.5+ seconds
    - Play petting sound effect
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

  - [~] 7.4 Implement Zoomies reaction
    - Apply custom wiggle animation to Cat_Element
    - Display speed-line emojis (💨) near Cat_Element
    - Play zoom/boing sound effect
    - Play petting sound effect
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

  - [ ]* 7.5 Write property test for petting sound playback
    - **Property 4: Petting Sound Playback**
    - **Validates: Requirements 4.3, 5.3, 6.4, 7.4, 8.1**
    - Test that for any reaction type, petting sound effect is played

  - [ ]* 7.6 Write property test for reaction-specific audio
    - **Property 6: Reaction-Specific Audio**
    - **Validates: Requirements 5.2, 7.3**
    - Test that Purring plays purr sound and Zoomies plays zoom sound

  - [ ]* 7.7 Write unit tests for reaction behaviors
    - Test Happy reaction applies correct animation and text overlay
    - Test Purring reaction plays looping purr sound for 2 seconds
    - Test Sleeping reaction applies scale and rotation transforms
    - Test Zoomies reaction applies wiggle animation and speed-line emojis
    - _Requirements: 4.1, 4.2, 5.1, 5.2, 6.1, 6.2, 6.3, 7.1, 7.2_

- [ ] 8. Implement main CatClickerApp controller
  - [~] 8.1 Create CatClickerApp class to coordinate components
    - Implement constructor to initialize all component instances
    - Implement async init() method to preload audio and validate DOM elements
    - Implement setupEventListeners() to attach click and touch event listeners
    - Implement handlePetAction(event) to increment counter and trigger reaction
    - Add null checks for DOM elements with graceful degradation
    - _Requirements: 3.6, 11.4_

  - [ ]* 8.2 Write property test for counter display synchronization
    - **Property 8: Counter Display Synchronization**
    - **Validates: Requirements 9.3**
    - Test that for any Pet_Action, displayed count matches internal state immediately

  - [ ]* 8.3 Write property test for touch and click equivalence
    - **Property 11: Touch and Click Equivalence**
    - **Validates: Requirements 11.4**
    - Test that mouse click and touch event produce identical results

  - [ ]* 8.4 Write unit tests for CatClickerApp
    - Test init() preloads audio and sets up event listeners
    - Test handlePetAction() increments counter and triggers reaction
    - Test setupEventListeners() attaches both click and touch handlers
    - Test application continues if DOM elements are missing
    - _Requirements: 8.3, 8.4, 11.4_

- [~] 9. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Implement responsive design and accessibility
  - [~] 10.1 Add responsive layout utilities
    - Ensure Cat_Element maintains square aspect ratio across all viewport sizes
    - Verify Cat_Element has minimum dimensions of 44px × 44px for touch accessibility
    - Test layout on viewport widths from 320px to 1920px
    - Ensure Pet_Counter remains visible and readable on mobile devices
    - Verify no scrolling is required (single-page layout)
    - _Requirements: 1.3, 1.5, 11.1, 11.2, 11.3, 11.5_

  - [ ]* 10.2 Write property test for cat element dimensions
    - **Property 10: Cat Element Dimensions**
    - **Validates: Requirements 1.3, 1.5**
    - Test that for any viewport size, Cat_Element maintains square aspect ratio and minimum 44×44px

  - [ ]* 10.3 Write property test for responsive functionality
    - **Property 12: Responsive Functionality**
    - **Validates: Requirements 11.1**
    - Test that for any viewport width 320-1920px, all core functionality works

  - [ ]* 10.4 Write property test for cat element centering
    - **Property 13: Cat Element Centering**
    - **Validates: Requirements 11.2**
    - Test that for any viewport size, Cat_Element is centered horizontally and vertically

  - [ ]* 10.5 Write unit tests for responsive design
    - Test Cat_Element remains centered at 320px, 768px, 1920px viewport widths
    - Test Pet_Counter is visible at mobile viewport sizes
    - Test touch events work on mobile devices
    - _Requirements: 11.1, 11.2, 11.3, 11.4_

- [ ] 11. Add audio assets and final integration
  - [~] 11.1 Add placeholder audio files or source free audio
    - Create or source pet.mp3 (subtle pop/meow sound)
    - Create or source purr.mp3 (2-second loopable purr)
    - Create or source zoom.mp3 (boing/zoom sound)
    - Place audio files in appropriate directory (e.g., /assets/audio/)
    - Update AudioPlayer paths to reference audio files
    - _Requirements: 8.1, 8.2, 8.3_

  - [~] 11.2 Wire all components together in index.html
    - Add script tag to load main JavaScript file
    - Initialize CatClickerApp on DOMContentLoaded
    - Verify all event listeners are attached
    - Test full click-to-reaction flow end-to-end
    - _Requirements: All requirements_

  - [ ]* 11.3 Write integration tests for full application flow
    - Test complete Pet_Action flow: click → counter increment → reaction → animation → audio
    - Test rapid clicking doesn't break application
    - Test application works without audio if files fail to load
    - _Requirements: 3.6, 8.4_

- [~] 12. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Property tests use fast-check library with minimum 100 iterations
- Unit tests use Jest or Vitest with jsdom for DOM testing
- Audio files can be sourced from free sound libraries (e.g., freesound.org, zapsplat.com)
- Custom Tailwind animations defined in script tag or external config
- All JavaScript classes use ES6+ syntax with proper encapsulation
