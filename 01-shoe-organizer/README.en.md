# 01. Shoe-Organizing Machine

> Camera-based XYZ gantry robot that tidies shoes · Capstone Design Project
> 🏆 **Encouragement Award**, Capstone Design Showcase, College of Information Technology (Dec 2026)

[🇰🇷 한국어](README.md) · [🇺🇸 English](README.en.md) · [⬅ Portfolio home](../README.en.md)

---

## Overview

| | |
|------|------|
| **Project** | An XYZ gantry robot that detects scattered shoes with a camera and moves them to assigned positions |
| **Duration** | Mar 2026 – Dec 2026 (10 months) |
| **Team** | 4 members |
| **Tech stack** | Fusion 360 (CAD), 3D printing, Arduino, stepper motor drivers (TB6560), linear rails, camera-based object detection |
| **My role** | Mechanical structure design, gripper design, circuit wiring |

## Problem

Tidying shoes is a simple task that everyone keeps putting off. This project set out to automate it:
**detect each shoe's position with a camera, pick it up with a three-axis XYZ gantry, and place it
in its assigned spot.**

Shoes are awkward objects for a robot. They vary in size, shape and material; they deform under
pressure; and their center of mass sits off to one side. **"What to grip, and how" was therefore the
central engineering problem** of this project — and the part I owned.

## What I did

### 1. Gripper design — design, print, verify, repeat

I designed a gripper capable of handling shoes of varying shapes. I modeled the structure in
Fusion 360, printed it, then tested it against real shoes to find out where it failed.

Most of my time went into **tolerance correction.** Repeatedly, the measured dimensions of a printed
part did not match the design, or assembly revealed interference that had not been visible in CAD.
Each time I ran the same cycle:

1. Measure the printed part and compare against the design dimensions
2. Determine whether the deviation came from print error or design error
3. Revise the model and reprint

Through this I learned something that CAD alone does not teach: **a design that is correct on screen
and a design that actually assembles are two different things** — and closing that gap means building
tolerance into the design from the start.

### 2. Gantry structure design

I designed the frame for three-axis motion, using linear rails for the axes and stepper motors with
TB6560 drivers to drive them. The main consideration was supporting the structure so that it would
not sag or oscillate while in motion.

> Note: the synchronized drive of the two Y-axis linear rails was handled by another team member.

### 3. Circuit wiring

I was responsible for wiring the motor drivers, controller and power supply.

## What I took away

- **The physical world has tolerances.** Unlike code, a mechanism can be "designed correctly and still
  not fit." I now design with that assumption, building tolerance in rather than discovering it later.
- **Designing from constraints.** Handling an irregular object like a shoe meant designing not an
  ideal gripper, but the gripper that this object required.
- **The rhythm of a 10-month team project.** Across two semesters rather than one, role allocation and
  schedule management visibly shaped the final result.

---

`[To be added] CAD drawings, photos of printed grippers, demo video`
