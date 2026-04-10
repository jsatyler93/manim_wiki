---
title: Camera Basics
manim_module: manim.camera.camera
related: [_overview.md, ../scenes/scene.md]
---

# Camera Basics

This page covers base camera concepts that do not belong to one specific scene subclass.

## Scope

- base camera ideas
- frame and viewport concepts
- how the camera differs from scene orchestration

## Relationship To Scene Pages

- use `scenes/` for scene classes
- use `camera/` for the viewpoint system itself

## Working Model

In practical Manim work, separate these ideas:

- scene: what objects exist and what animations run
- camera: how that scene is viewed
- frame: the visible region for moving-camera workflows

Most everyday work will use `Scene`, `MovingCameraScene`, or `ThreeDScene`, but it helps to keep the camera layer conceptually separate.

## High-Value Questions This Section Should Answer

- when should a page live in `camera/` versus `scenes/`
- what part of a zoom/pan workflow is a frame operation
- what part of a 3D workflow is camera orientation versus object motion

## Current Split In This Vault

- [[moving_camera]] for frame-based 2D camera motion
- [[three_d_camera]] for orientation/orbit control
- [[../scenes/moving_camera_scene]] for scene-level usage
- [[../scenes/three_d_scene]] for scene-level 3D orchestration
