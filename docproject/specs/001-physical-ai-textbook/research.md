# Research & Decisions

This document records the key technical decisions made during the planning phase of the "AI-Native Textbook on Physical AI & Humanoid Robotics" project.

## 1. ROS Distribution

- **Decision**: [NEEDS CLARIFICATION: Humble (LTS) or Iron?]
- **Rationale**: [NEEDS CLARIFICATION]
- **Alternatives Considered**:
  - **Humble (LTS)**: Provides long-term support and stability, which is ideal for a textbook that needs to remain relevant and functional for a long time.
  - **Iron**: Offers the latest features, but may be less stable and has a shorter support lifespan.

## 2. Simulation Priority

- **Decision**: [NEEDS CLARIFICATION: Gazebo-first or Isaac Sim-first?]
- **Rationale**: [NEEDS CLARIFICATION]
- **Alternatives Considered**:
  - **Gazebo-first**: More accessible to users without high-end NVIDIA GPUs and is the standard for general-purpose robotics simulation in the ROS ecosystem.
  - **Isaac Sim-first**: Offers higher fidelity, photorealistic rendering, and tight integration with NVIDIA's AI stack, but requires a powerful NVIDIA GPU.

## 3. Cloud vs On-Prem Default Lab Setup

- **Decision**: [NEEDS CLARIFICATION: Local workstation or Cloud GPU?]
- **Rationale**: [NEEDS CLARIFICATION]
- **Alternatives Considered**:
  - **Local workstation**: No cost for compute, more control over the environment. However, it requires users to have capable hardware.
  - **Cloud GPU**: Accessible from any machine, provides powerful hardware for demanding simulations. However, it incurs costs.

## 4. Capstone Project Complexity

- **Decision**: [NEEDS CLARIFICATION: Navigation + Vision only or Full VLA + manipulation?]
- **Rationale**: [NEEDS CLARIFICATION]
- **Alternatives Considered**:
  - **Navigation + Vision only**: More reproducible for a wider range of students and hardware setups.
  - **Full VLA + manipulation**: More impressive and impactful for a capstone project, but may be harder for all students to complete successfully.

## 5. Personalization Depth

- **Decision**: [NEEDS CLARIFICATION: Explanations only or Exercises + Labs as well?]
- **Rationale**: [NEEDS CLARIFICATION]
- **Alternatives Considered**:
  - **Explanations only**: Simpler to implement and still provides value to the learner.
  - **Exercises + Labs as well**: Offers a more deeply personalized learning experience, but significantly increases the complexity of the content generation and platform development.
