# picoTracker Smoke Test Checklist

This document outlines a comprehensive set of smoke tests for verifying the core functionality of the picoTracker. These tests should be performed after significant changes to ensure basic functionality remains intact.

## Usage Instructions

1. Run through each sections tests
2. Mark each test as passed (✓) or failed (✗)
3. Note any issues or observations in the test log, open any new issues on GitHub as required
4. For MIDI tests, ensure proper MIDI connections are established with TRS and USB
5. For audio tests, use appropriate monitoring equipment, _**be very careful**_ when testing Line Level output!!

## Projects

1. **Boots into last loaded project**
   - Verify project state is restored correctly
   - Check if playback position is maintained
   - Confirm all instruments and samples are loaded

2. **Project Management**
   - Create new project
   - Edit project name
   - Generate random name
   - Save project
   - Load "Tardline" project
   - Load "single cycles ac" project
   - Verify project metadata is saved/loaded correctly

## Editing

1. **Basic Creation**
   - Create new chain
   - Create new phrase
   - Add notes
   - Create Sample instrument

2. **Sample Management**
   - Import sample into instrument
   - Verify sample properties (sample rate, bit depth)
   - Test different sample formats (WAV, AIFF)
   - Check sample normalization on import

3. **Real-time Editing**
   - Playback sequencer
   - While playing:
     - Edit instrument volume/pan
     - Adjust root note
     - Modify ADSR envelope
     - Change filter settings
     - Test instrument-specific parameters

## Playback

1. **Basic Playback**
   - Play back "Tardline" project
   - Play back "single cycles ac" project
   - Test stop/start/continue
   - Verify tempo changes take effect immediately

2. **UI Interaction During Playback**
   - Navigate to mixer screen
   - Change channel volumes
   - Adjust master volume
   - Mute/solo channels
   - Test effect sends

3. **Rendering**
   - Render mixdown (full length)
   - Stop mixdown after 20s and verify partial render
   - Restart and render to end
   - Render stems (all channels)
   - Stop stem rendering after 20s
   - Restart and complete stem rendering

## Device

1. **Audio Output**
   - Test HP (Headphone) output
   - Test Line out
   - Test both HP Low and HP High gain settings
   - Verify no clipping at maximum volume
   - Test mono compatibility

2. **Hardware Controls**
   - Test all physical buttons
   - Test encoder rotation and push
   - Verify LED feedback
   - Test power management (sleep/wake)

## MIDI Functionality

1. **MIDI Clock Sync**
   - Test internal clock mode
   - Test external MIDI clock sync
   - Verify tempo calculation from MIDI clock
   - Test MIDI start/stop/continue messages

2. **MIDI Control**
   - Test MIDI note input
   - Verify MIDI channel routing
   - Test MIDI CC parameter control
   - Check MIDI learn functionality

3. **MIDI Controllers**
   - Test Novation Launchpad Mini Mk3 integration
   - Verify LED feedback
   - Test chain triggering
   - Check button mapping

## UI/UX

1. **Screen Navigation**
   - Test all screen transitions
   - Verify focus management between UI elements
   - Test keyboard shortcuts
   - Check context-sensitive help

2. **Thread Safety**
   - Verify no UI freezes during heavy processing
   - Check for race conditions between audio and UI threads
   - Test rapid UI updates during playback

## File Operations

1. **Sample Management**
   - Import multiple samples in sequence
   - Test sample trimming/normalization
   - Verify sample playback at different pitches
   - Check memory usage with large samples

2. **Project Management**
   - Create multiple projects
   - Copy/paste between projects
   - Verify project integrity after save/load

## Performance

1. **CPU Usage**
   - Monitor CPU usage during playback
   - Test with maximum polyphony
   - Check for audio dropouts

2. **Memory Management**
   - Test with large projects
   - Verify proper cleanup after object deletion
   - Check for memory leaks

## Error Handling

1. **File Operations**
   - Test loading corrupted project files
   - Verify graceful handling of missing samples
   - Test disk full scenarios

2. **MIDI**
   - Test with invalid MIDI data
   - Verify handling of MIDI buffer overflows
   - Test with multiple MIDI devices connected

