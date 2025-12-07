# Data Model for Module 2: Digital Twin (Gazebo & Unity)

This document outlines the key conceptual entities relevant to the content of "Module 2: Digital Twin (Gazebo & Unity)." These are not software data models for an application, but rather the core concepts that are explained and discussed within the educational module.

## Entities

### Digital Twin
- **Description**: A virtual model or representation of a physical robotic system. It aims to mirror the physical counterpart's behavior, properties, and state.
- **Key Attributes (Conceptual)**:
    - **Physical Properties**: Mass, inertia, collision meshes, joint limits, material properties.
    - **Kinematics/Dynamics**: Joint positions, velocities, accelerations; forces and torques acting on the system.
    - **Sensor Suite**: Data streams from virtual sensors (e.g., LiDAR, Depth, IMU).
- **Relationships**:
    - "Contains" multiple `Simulated Sensor` entities.
    - "Interacts with" a `Physics Simulation` environment.
- **Validation Rules (Conceptual)**:
    - Must accurately represent the physical robot it is mimicking.
    - Its virtual sensors must generate data consistent with the simulated environment.

### Physics Simulation
- **Description**: The computational environment or engine responsible for applying physical laws to the digital twin. It calculates interactions like gravity, collisions, and joint movements.
- **Key Attributes (Conceptual)**:
    - **Gravity Vector**: Defines the direction and magnitude of gravitational force.
    - **Collision Engine**: Detects and resolves overlaps between virtual objects.
    - **Time Step**: The discrete interval at which the simulation advances.
    - **Friction/Restitution Coefficients**: Properties defining surface interactions.
- **Relationships**:
    - "Acts upon" `Digital Twin` entities.
    - "Receives input from" and "influences" `Simulated Sensor` entities.
- **Validation Rules (Conceptual)**:
    - Must adhere to real-world physics principles (within the scope of the simulation engine).
    - Must provide stable and consistent results for a given set of inputs.

### Simulated Sensor
- **Description**: A virtual sensor (e.g., LiDAR, Depth camera, IMU) integrated into the digital twin, designed to emulate the data output of its real-world counterpart.
- **Key Attributes (Conceptual)**:
    - **Sensor Type**: LiDAR, Depth Camera, IMU, Camera, etc.
    - **Mounting Location**: Position and orientation relative to the digital twin's body.
    - **Output Data Format**: Point cloud, depth map, orientation/acceleration vectors, image.
    - **Noise Characteristics**: Virtual noise models to simulate real-world sensor imperfections.
    - **Field of View/Range**: Operational limits of the sensor.
- **Relationships**:
    - "Belongs to" a `Digital Twin`.
    - "Gathers data from" the `Physics Simulation` environment and other virtual objects.
- **Validation Rules (Conceptual)**:
    - Must accurately reflect the behavior and output of the real-world sensor it emulates.
    - Its data must be consistent with the simulated environment.
