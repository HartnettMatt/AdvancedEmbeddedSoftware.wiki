# Whiteboard-Wiping Robot – Project Schedule

This schedule breaks down the work into three one-week sprints, following the Agile Scrum structure for the course.

---

## Sprint 1: Bring-up & Motor Control (Week 1)
**Goal:** Get the Pi Zero W running a Buildroot image and verify motor movement.

### Tasks:
- [ ] Set up Buildroot for Raspberry Pi Zero W
- [ ] Enable SSH and GPIO in the image
- [ ] Test basic GPIO output (LED or print statements)
- [ ] Wire up motor driver and one motor
- [ ] Write minimal motor control app (forward, backward, stop)
- [ ] Push code and image to GitHub

### Deliverables:
- Pi boots into custom Buildroot image
- Motors move under software control
- Code and config version-controlled

---

## Sprint 2: Sensors & Edge Detection (Week 2)
**Goal:** Add and test distance sensors to detect the whiteboard edge.

### Tasks:
- [ ] Integrate IR or ToF sensor via GPIO/I2C
- [ ] Test sensor distance readings
- [ ] Write safety logic to stop motors near edges
- [ ] Combine motor control + edge detection into main loop
- [ ] Begin building robot chassis and mounting sensors

### Deliverables:
- Robot can move and stop automatically at an edge
- Sensor values printed/logged in real-time
- Physical structure supports at least one test run

---

## Sprint 3: Autonomous Wipe & Polish (Week 3)
**Goal:** Make it actually clean a whiteboard autonomously.

### Tasks:
- [ ] Write a simple cleaning pattern (zig-zag, spiral, random)
- [ ] Finalize physical robot frame with magnets and cloth
- [ ] Add optional remote start (e.g., button, MQTT, or SSH)
- [ ] Record video of wipe cycle
- [ ] Polish code, comment, and README for final turn-in

### Deliverables:
- Robot moves safely and wipes at least part of a board
- Final repo includes working code, build instructions
- Video or demo run available

---

## Links
- [Project Overview](https://github.com/HartnettMatt/AdvancedEmbeddedSoftware/tree/main/final-project/README.md)
- [Issue Tracker](https://github.com/HartnettMatt/AdvancedEmbeddedSoftware/issues)
