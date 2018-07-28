Rework of Manual Tree Structure
======================

The document's structure on official Blender manual is somewhat messy, with no contexts or sub themes, along with some pages that don't belong in there. My proposal is to make a context based manual:

_:heavy_check_mark: = Complete, :white_check_mark: = Must be re-written, Blank = Not started_

**MANUAL**
- Introduction :white_check_mark: 
   - Briefing :heavy_check_mark: 
   - A Deeper Look :heavy_check_mark: 
   - Game Logic Screen Layout :heavy_check_mark: 
   - Compatibility Notes :heavy_check_mark: 
- Tutorials :white_check_mark: 
   - Getting Started :white_check_mark: 
      - Basic Concepts
      - Moving A Cube
      - Playing An Animation
      - Using Linked Libraries In Game
   - Introducing Python :white_check_mark: 
      - Basic Concepts
      - Moving A Cube
      - Playing An Animation
      - Dealing With Group Instances
      - Setting Up A Python Component
- Editors :white_check_mark: 
   - Properties Editor :heavy_check_mark: 
      - Render :heavy_check_mark: 
      - Scene :heavy_check_mark: 
      - World :heavy_check_mark: 
      - Object :heavy_check_mark: 
      - Constraints
      - Texture
      - Physics
      - Materials :white_check_mark: 
      - Data
   - Logic Editor
      - Properties Panel
      - Logic Bricks Area
      - Components Panel
- Logic _(Will be reworked with the release of logic nodes)_  :white_check_mark: 
   - Introduction :white_check_mark: 
   - Sensors :white_check_mark: 
   - Controllers :white_check_mark: 
   - Actuators :white_check_mark: 
   - Properties :white_check_mark: 
   - States :white_check_mark: 
   - Components
- Release Game :white_check_mark: 
   - Licensing of Games :white_check_mark: 
   - Performance Considerations :heavy_check_mark: 
   - Standalone Player :white_check_mark: 
   - Release Procedure
- About this Manual :heavy_check_mark: 
   - Introduction to the UPBGE Manual :heavy_check_mark: 
   - License :heavy_check_mark: 
   - What’s New :heavy_check_mark:

**API REFERENCE**
- UPBGE Modules (bge) :heavy_check_mark: 
- Audio System (aud) :heavy_check_mark: 
- OpenGL Wrapper (bgl) :heavy_check_mark: 
- Font Drawing (blf) :heavy_check_mark: 
- Math Types & Utilities (mathutils) :heavy_check_mark: 