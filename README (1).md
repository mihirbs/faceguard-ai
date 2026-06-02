# FaceGuard – AI Facial Recognition & Security System

A two-part project that builds an AI-powered biometric access control system and then puts it through a full adversarial security assessment.

---

## Project 1 – FaceGuard System

A convolutional neural network (CNN) trained to recognise 40 individuals from 64×64 grayscale face images. The system acts as a server room access gate — it identifies who is standing at the door and automatically grants or denies entry based on their role.

**How it works:**
- Trained on the Olivetti Faces dataset with data augmentation (flips, rotations, shifts) to improve generalisation
- Two-block CNN architecture with batch normalisation and dropout to prevent overfitting
- An access control function maps predictions to roles (CEO, CTO, System Administrator) and makes the grant/deny decision
- Achieved **99% test accuracy** with 100% recognition for all authorised personnel

---

## Project 2 – Red Team / Blue Team Assessment

A full adversarial security simulation using FaceGuard as the target. The project is split into two roles:

**Red Team (Attacker)**
- Steals the model using only black-box API access — querying it like a normal user and training a surrogate copy from the responses
- Uses two adversarial attack methods (FGSM and PGD) to craft fake face images that fool the model
- Tests whether those fake images transfer across to the real system without ever accessing its internals
- Achieved up to a **97.25% attack transfer rate**

**Blue Team (Defender)**
- Hardens FaceGuard using adversarial training — generating attacks during training and forcing the model to learn from them
- Retained **94.25% clean accuracy** while dramatically improving resistance to adversarial inputs

---

## Tech Stack

- **PyTorch** — model architecture, training, and gradient-based attacks
- **scikit-learn** — dataset loading and stratified train/test splitting
- **NumPy / SciPy** — data augmentation
- **Matplotlib** — robustness curves and access control visualisation

---

## Files

```
├── CW1_Mihir_Brijesh_Solanki.ipynb   # FaceGuard: CNN design, training & access control
└── CW2_Mihir_Brijesh_Solanki.ipynb   # Red/Blue team: model stealing, attacks & defence
```
