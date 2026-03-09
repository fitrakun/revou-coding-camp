# Design Document: Cat Clicker Web App

## Overview

The Cat Clicker Web App is a single-page web application that provides an interactive, delightful experience centered around clicking (petting) a minimalist cat character. The application combines modern web technologies (HTML5, Tailwind CSS via CDN, Vanilla JavaScript) with a soft glassmorphism aesthetic to create an engaging, playful interface.

The core interaction loop is simple: users click the cat, which triggers one of four random reactions (Happy, Purring, Sleeping, or Zoomies), each with unique visual animations and audio feedback. A pet counter tracks user engagement, providing a sense of progression.

The design prioritizes simplicity, responsiveness, and immediate feedback to create a satisfying user experience across all devices.

## Architecture

The application follows a simple client-side architecture with three main layers:

### Presentation Layer
- Single HTML5 page with semantic structure
- Tailwind CSS (CDN) for styling with custom glassmorphism utilities
- Custom Tailwind keyframe animations for unique reactions
- Responsive layout using Flexbox and Tailwind utilities

### Application Layer
- Vanilla JavaScript modules organized by responsibility:
  - **ReactionEngine**: Handles random reaction selection and orchestration
  - **AnimationController**: Manages CSS class application and removal for animations
  - **AudioPlayer**: Manages audio playback and error handling
  - **PetCounter**: Tracks and displays pet count state

### Data Layer
- In-memory state management (no persistence required)
- Audio assets loaded via HTML5 Audio API
- No external API calls or backend services

### Component Interaction Flow

```mermaid
graph TD
    A[User Click Event] --> B[Event Listener]
    B --> C[ReactionEngine.selectReaction]
    C --> D{Random Number 1-100}
    D -->|1-40| E[Happy Reaction]
    D -->|41-70| F[Purring Reaction]
    D -->|71-90| G[Sleeping Reaction]
    D -->|91-100| H[Zoomies Reaction]
    E --> I[AnimationController]
    F --> I
    G --> I
    H --> I
    E --> J[AudioPlayer]
    F --> J
    G --> J
    H --> J
    B --> K[PetCounter.increment]
    I --> L[Update DOM]
    J --> M[Play Audio]
    K --> L
```

## Components and Interfaces

### 1. ReactionEngine

**Responsibility**: Determines which reaction to trigger based on weighted randomness.

**Interface**:
```javascript
class ReactionEngine {
  /**
   * Selects a reaction based on random number generation
   * @returns {string} One of: 'happy', 'purring', 'sleeping', 'zoomies'
   */
  selectReaction()
  
  /**
   * Executes the selected reaction by coordinating animation and audio
   * @param {string} reactionType - The reaction to execute
   */
  executeReaction(reactionType)
}
```

**Reaction Probability Distribution**:
- Happy: 40% (1-40)
- Purring: 30% (41-70)
- Sleeping: 20% (71-90)
- Zoomies: 10% (91-100)

### 2. AnimationController

**Responsibility**: Applies and removes CSS animations and visual effects.

**Interface**:
```javascript
class AnimationController {
  /**
   * Applies animation to the cat element
   * @param {HTMLElement} element - The cat element
   * @param {string} animationType - Animation class to apply
   * @param {number} duration - Duration in milliseconds
   */
  applyAnimation(element, animationType, duration)
  
  /**
   * Displays text overlay with fade-out effect
   * @param {string} text - Text to display
   * @param {number} duration - Display duration in milliseconds
   */
  showTextOverlay(text, duration)
  
  /**
   * Displays emoji effects (e.g., Zzz, speed lines)
   * @param {string} emoji - Emoji to display
   * @param {string} position - Position relative to cat
   */
  showEmojiEffect(emoji, position)
  
  /**
   * Removes all active animations and effects
   */
  clearAnimations()
}
```

### 3. AudioPlayer

**Responsibility**: Manages audio playback with graceful error handling.

**Interface**:
```javascript
class AudioPlayer {
  /**
   * Preloads all audio files
   * @returns {Promise<void>}
   */
  preloadAudio()
  
  /**
   * Plays a sound effect
   * @param {string} soundName - Name of the sound to play
   * @returns {Promise<void>}
   */
  playSound(soundName)
  
  /**
   * Plays a looping sound for specified duration
   * @param {string} soundName - Name of the sound to play
   * @param {number} duration - Duration in milliseconds
   */
  playLoopingSound(soundName, duration)
  
  /**
   * Stops all currently playing sounds
   */
  stopAll()
}
```

**Audio Assets**:
- `pet.mp3` - Subtle pop/meow sound for all pet actions
- `purr.mp3` - 2-second purring sound (loopable)
- `zoom.mp3` - Boing/zoom sound for zoomies reaction

### 4. PetCounter

**Responsibility**: Tracks and displays the total number of pet actions.

**Interface**:
```javascript
class PetCounter {
  /**
   * Increments the pet count by 1
   */
  increment()
  
  /**
   * Gets the current pet count
   * @returns {number}
   */
  getCount()
  
  /**
   * Updates the DOM display with current count
   */
  updateDisplay()
  
  /**
   * Resets the counter to 0
   */
  reset()
}
```

### 5. Main Application Controller

**Responsibility**: Initializes components and coordinates the application lifecycle.

**Interface**:
```javascript
class CatClickerApp {
  /**
   * Initializes the application
   */
  async init()
  
  /**
   * Handles pet action (click event)
   * @param {Event} event - Click event
   */
  handlePetAction(event)
  
  /**
   * Sets up event listeners
   */
  setupEventListeners()
}
```

## Data Models

### PetCounterState
```javascript
{
  count: number // Total number of pet actions, initialized to 0
}
```

### ReactionConfig
```javascript
{
  type: string,        // 'happy' | 'purring' | 'sleeping' | 'zoomies'
  animation: string,   // CSS class name for animation
  audioFiles: string[], // Array of audio file names to play
  textOverlay: string, // Optional text to display
  emojiEffect: {       // Optional emoji effect
    emoji: string,
    position: string
  },
  duration: number     // Duration in milliseconds
}
```

### AudioState
```javascript
{
  loaded: boolean,           // Whether audio files are preloaded
  audioObjects: Map<string, HTMLAudioElement>, // Map of sound names to Audio objects
  currentlyPlaying: Set<HTMLAudioElement>      // Set of currently playing audio
}
```

### AnimationState
```javascript
{
  activeAnimations: Set<string>, // Set of currently active animation class names
  overlayElement: HTMLElement,   // Reference to text overlay element
  emojiElements: HTMLElement[]   // Array of active emoji effect elements
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Reaction Selection Mapping

*For any* random number between 1 and 100 (inclusive), the ReactionEngine SHALL select exactly one reaction according to the defined ranges: Happy (1-40), Purring (41-70), Sleeping (71-90), or Zoomies (91-100).

**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 2: Pet Counter Increment

*For any* initial pet count value, when a Pet_Action occurs, the pet count SHALL increase by exactly 1.

**Validates: Requirements 3.6**

### Property 3: Reaction Animation Application

*For any* reaction type (Happy, Purring, Sleeping, Zoomies), when that reaction is triggered, the Cat_Element SHALL have the correct animation applied: animate-bounce for Happy, animate-pulse for Purring, scale-90 and rotate-6 for Sleeping, or wiggle animation for Zoomies.

**Validates: Requirements 4.1, 5.1, 6.1, 6.2, 7.1**

### Property 4: Petting Sound Playback

*For any* reaction type, when that reaction is triggered, the Audio_Player SHALL play the petting sound effect.

**Validates: Requirements 4.3, 5.3, 6.4, 7.4, 8.1**

### Property 5: Reaction Visual Effects

*For any* reaction type that includes visual effects (Happy with text overlay, Sleeping with Zzz emojis, Zoomies with speed-line emojis), when that reaction is triggered, the correct visual effect SHALL be displayed in the DOM.

**Validates: Requirements 4.2, 6.3, 7.2**

### Property 6: Reaction-Specific Audio

*For any* reaction type that includes specific audio (Purring with purr sound, Zoomies with zoom sound), when that reaction is triggered, the Audio_Player SHALL play the correct reaction-specific sound effect in addition to the petting sound.

**Validates: Requirements 5.2, 7.3**

### Property 7: Counter Display Format

*For any* pet count value n, the Pet_Counter display SHALL show the text "Total Pets: n ✨" where n is the current count.

**Validates: Requirements 9.2**

### Property 8: Counter Display Synchronization

*For any* Pet_Action, the displayed pet count SHALL match the internal pet count state immediately after the action completes.

**Validates: Requirements 9.3**

### Property 9: Audio Error Resilience

*For any* audio file that fails to load, the Application SHALL continue to function and allow Pet_Actions without throwing errors or blocking interaction.

**Validates: Requirements 8.4**

### Property 10: Cat Element Dimensions

*For any* viewport size, the Cat_Element SHALL maintain a square aspect ratio (width equals height) and have minimum dimensions of at least 44px × 44px for touch accessibility.

**Validates: Requirements 1.3, 1.5**

### Property 11: Touch and Click Equivalence

*For any* interaction method (mouse click or touch event), triggering a Pet_Action SHALL produce identical results: incrementing the counter by 1 and triggering a reaction.

**Validates: Requirements 11.4**

### Property 12: Responsive Functionality

*For any* viewport width between 320px and 1920px, all core functionality SHALL work correctly: Pet_Actions trigger reactions, counter increments, animations play, and audio plays (if loaded).

**Validates: Requirements 11.1**

### Property 13: Cat Element Centering

*For any* viewport size, the Cat_Element SHALL be positioned in the center of the viewport both horizontally and vertically.

**Validates: Requirements 11.2**

## Error Handling

### Audio Loading Failures

The application must gracefully handle audio loading failures to ensure the core interaction remains functional even without sound:

1. **Preload with Try-Catch**: Wrap audio preloading in try-catch blocks to catch loading errors
2. **Silent Fallback**: If audio fails to load, log the error to console but continue execution
3. **Conditional Playback**: Before playing any sound, check if the Audio object exists and is loaded
4. **User Feedback**: Optionally display a subtle notification that audio is unavailable (non-blocking)

```javascript
async preloadAudio() {
  try {
    await this.audioObjects.get('pet').load();
  } catch (error) {
    console.warn('Failed to load pet sound:', error);
    // Continue without audio
  }
}

playSound(soundName) {
  const audio = this.audioObjects.get(soundName);
  if (audio && audio.readyState >= 2) {
    audio.play().catch(err => console.warn('Audio playback failed:', err));
  }
}
```

### Animation Cleanup

Ensure animations don't stack or interfere with each other:

1. **Clear Previous Animations**: Before applying a new animation, remove all existing animation classes
2. **Timeout Management**: Track animation timeouts and clear them if a new Pet_Action occurs during an active animation
3. **DOM Cleanup**: Remove temporary overlay and emoji elements after their display duration expires

```javascript
clearAnimations() {
  // Remove all animation classes
  this.activeAnimations.forEach(className => {
    this.catElement.classList.remove(className);
  });
  this.activeAnimations.clear();
  
  // Remove overlay and emoji elements
  this.overlayElement?.remove();
  this.emojiElements.forEach(el => el.remove());
  this.emojiElements = [];
}
```

### Rapid Click Handling

Prevent issues from users clicking rapidly:

1. **Debouncing**: Optionally add a small debounce (50-100ms) to prevent excessive rapid clicks
2. **Animation Interruption**: Allow new Pet_Actions to interrupt ongoing animations gracefully
3. **Audio Overlap**: Use separate Audio instances for each sound type to allow overlapping playback without conflicts

### Missing DOM Elements

Handle cases where expected DOM elements might not exist:

1. **Null Checks**: Always check if DOM elements exist before manipulating them
2. **Initialization Validation**: Validate that all required elements exist during app initialization
3. **Graceful Degradation**: If optional elements (like overlay containers) are missing, skip those features but continue core functionality

## Testing Strategy

### Dual Testing Approach

The Cat Clicker Web App will use both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, initial state, and error conditions
- **Property tests**: Verify universal properties across all inputs using randomization

### Unit Testing

Unit tests will focus on:

1. **Initial State**: Verify the application initializes correctly (counter at 0, cat element centered, Tailwind loaded)
2. **Specific Examples**: Test that clicking triggers a reaction, specific reaction types apply correct animations
3. **Edge Cases**: Test audio loading failures, missing DOM elements, rapid clicking
4. **Integration Points**: Test that ReactionEngine coordinates with AnimationController and AudioPlayer correctly
5. **DOM Structure**: Verify glassmorphism styling classes are applied, layout structure is correct

**Example Unit Tests**:
```javascript
describe('CatClickerApp Initialization', () => {
  test('counter initializes at 0', () => {
    const app = new CatClickerApp();
    expect(app.petCounter.getCount()).toBe(0);
  });
  
  test('cat element is centered on load', () => {
    const catElement = document.getElementById('cat');
    const styles = window.getComputedStyle(catElement);
    expect(styles.display).toBe('flex');
    expect(styles.justifyContent).toBe('center');
  });
  
  test('application continues without audio on load failure', async () => {
    // Mock audio loading failure
    jest.spyOn(HTMLAudioElement.prototype, 'load').mockRejectedValue(new Error('Load failed'));
    
    const app = new CatClickerApp();
    await app.init();
    
    // Should not throw, app should still work
    expect(() => app.handlePetAction()).not.toThrow();
  });
});
```

### Property-Based Testing

Property-based tests will verify universal properties using randomization. We'll use **fast-check** (JavaScript property-based testing library) configured to run a minimum of 100 iterations per test.

Each property test will reference its corresponding design document property using a comment tag.

**Property Test Configuration**:
```javascript
import fc from 'fast-check';

// Configure for minimum 100 iterations
const testConfig = { numRuns: 100 };
```

**Example Property Tests**:

```javascript
describe('Correctness Properties', () => {
  // Feature: cat-clicker-web-app, Property 1: Reaction Selection Mapping
  test('Property 1: For any random number 1-100, correct reaction is selected', () => {
    fc.assert(
      fc.property(fc.integer({ min: 1, max: 100 }), (randomNum) => {
        const engine = new ReactionEngine();
        const reaction = engine.selectReactionFromNumber(randomNum);
        
        if (randomNum >= 1 && randomNum <= 40) {
          expect(reaction).toBe('happy');
        } else if (randomNum >= 41 && randomNum <= 70) {
          expect(reaction).toBe('purring');
        } else if (randomNum >= 71 && randomNum <= 90) {
          expect(reaction).toBe('sleeping');
        } else if (randomNum >= 91 && randomNum <= 100) {
          expect(reaction).toBe('zoomies');
        }
      }),
      testConfig
    );
  });
  
  // Feature: cat-clicker-web-app, Property 2: Pet Counter Increment
  test('Property 2: For any initial count, pet action increments by exactly 1', () => {
    fc.assert(
      fc.property(fc.integer({ min: 0, max: 10000 }), (initialCount) => {
        const counter = new PetCounter();
        counter.count = initialCount;
        
        counter.increment();
        
        expect(counter.getCount()).toBe(initialCount + 1);
      }),
      testConfig
    );
  });
  
  // Feature: cat-clicker-web-app, Property 7: Counter Display Format
  test('Property 7: For any count value, display shows correct format', () => {
    fc.assert(
      fc.property(fc.integer({ min: 0, max: 10000 }), (count) => {
        const counter = new PetCounter();
        counter.count = count;
        counter.updateDisplay();
        
        const displayText = document.getElementById('pet-counter').textContent;
        expect(displayText).toBe(`Total Pets: ${count} ✨`);
      }),
      testConfig
    );
  });
  
  // Feature: cat-clicker-web-app, Property 12: Responsive Functionality
  test('Property 12: For any viewport width 320-1920px, core functionality works', () => {
    fc.assert(
      fc.property(fc.integer({ min: 320, max: 1920 }), (viewportWidth) => {
        // Set viewport width
        window.innerWidth = viewportWidth;
        window.dispatchEvent(new Event('resize'));
        
        const app = new CatClickerApp();
        const initialCount = app.petCounter.getCount();
        
        // Trigger pet action
        app.handlePetAction();
        
        // Counter should increment regardless of viewport size
        expect(app.petCounter.getCount()).toBe(initialCount + 1);
      }),
      testConfig
    );
  });
});
```

### Test Coverage Goals

- **Unit Test Coverage**: Aim for 80%+ code coverage
- **Property Test Coverage**: All 13 correctness properties must have corresponding property-based tests
- **Integration Testing**: Test the full click-to-reaction flow end-to-end
- **Cross-Browser Testing**: Manually test on Chrome, Firefox, Safari, and mobile browsers
- **Accessibility Testing**: Verify touch target sizes meet WCAG guidelines (44×44px minimum)

### Testing Tools

- **Test Framework**: Jest or Vitest
- **Property-Based Testing**: fast-check
- **DOM Testing**: jsdom or @testing-library/dom
- **Audio Mocking**: Mock HTMLAudioElement for consistent testing
- **Coverage**: Istanbul/nyc for code coverage reporting
