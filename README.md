# Arduino UNO R4 WiFi — Educational Wi-Fi Beacon & Security Lab

A lightweight, ethical cybersecurity teaching lab designed for the **Arduino UNO R4 WiFi**. This repository provides an educational demonstration of IEEE 802.11 management frames (Beacon frames) and captive portal mechanics within a strictly isolated, safe classroom environment.

---

## 🎯 Educational Objectives

* **Demystify Wi-Fi Discovery:** Explain how client devices discover Access Points via passive scanning of 802.11 beacon management frames.
* **Highlight Trust Vulnerabilities:** Demonstrate that visible SSID broadcast names can be forged or rotated arbitrarily by any low-cost microcontroller.
* **Promote Ethical Awareness:** Foster understanding of public network threats (Rogue APs, unencrypted cleartext forms) and reinforce defensive cyber hygiene.
* **Universal Accessibility:** Compliant with photosensitive safety standards (no flickering LED strobes) and optimized for screen readers and dyslexia-friendly typography.

---

## 🧰 Hardware Requirements

* **Board:** [Arduino UNO R4 WiFi](https://store.arduino.cc/products/uno-r4-wifi) (Renesas RA4M1 + ESP32-S3).
* **Interface Cable:** USB-C to USB-A/C data cable.
* **Testing Client:** Any Wi-Fi enabled smartphone, tablet, or laptop.

---

🚀 Quick Start
1. Prerequisites
Install Arduino IDE (v2.x or later).

Install the Arduino UNO R4 Boards package via the Boards Manager.

Include the default WiFiS3 and Arduino_LED_Matrix libraries (bundled automatically with the board core).

2. Flashing the Beacon Rotation Lab
Connect the Arduino UNO R4 WiFi to your workstation via USB-C.

Open sketches/BeaconRotationDemo/BeaconRotationDemo.ino in the Arduino IDE.

Select Tools > Board > Arduino UNO R4 Boards > Arduino UNO R4 WiFi.

Select the corresponding serial COM port under Tools > Port.

Click Upload (or press Ctrl + U / Cmd + U).

Open the Serial Monitor (Ctrl + Shift + M) and set the baud rate to 115200.

💻 Source Code: BeaconRotationDemo.ino
C++
#include "WiFiS3.h"
#include "Arduino_LED_Matrix.h"

// Educational SSIDs rotated sequentially
const char* listeSSID[] = {
  "LAB_CYBER_TEST_A",
  "LAB_CYBER_TEST_B",
  "LAB_CYBER_TEST_C"
};

const int nbReseaux = 3;
int indexActuel = 0;
unsigned long dernierChangement = 0;
const unsigned long intervalle = 10000; // 10-second non-blocking rotation

ArduinoLEDMatrix matrix;

// Photosensitive-safe static antenna glyph for the 12x8 LED Matrix
const uint32_t antenneFrame[] = {
    0x00240024,
    0x00180018,
    0x00180018
};

void setup() {
  Serial.begin(115200);
  while (!Serial);

  matrix.begin();
  matrix.loadFrame(antenneFrame);

  Serial.println("=================================================");
  Serial.println("   DEMONSTRATION : DIFFUSION DE BALISES WI-FI   ");
  Serial.println("=================================================");

  demarrerPointAcces(indexActuel);
}

void loop() {
  // Non-blocking timer check
  if (millis() - dernierChangement >= intervalle) {
    dernierChangement = millis();
    indexActuel = (indexActuel + 1) % nbReseaux;
    demarrerPointAcces(indexActuel);
  }
}

void demarrerPointAcces(int index) {
  WiFi.end(); // Stop active AP instance
  delay(100);

  const char* nomReseau = listeSSID[index];
  int status = WiFi.beginAP(nomReseau);

  if (status == WL_AP_LISTENING) {
    Serial.print("[DIFFUSION ACTIVE] Nouvelle balise SSID : ");
    Serial.println(nomReseau);
    Serial.print("                   Canal Wi-Fi par defaut | IP : ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("[ERREUR] Impossible d'initialiser le point d'acces.");
  }
}
🔬 Lab Demonstration Protocol
Observe Serial Output: Verify that the Access Point initiates and outputs the current broadcast status at 115200 baud.

Scan on Client Device: Open the Wi-Fi configuration menu on a test smartphone.

Verify Beacon Propagation: Note the discovery of LAB_CYBER_TEST_A. Within 10 to 15 seconds, witness the client device update its discovery table to LAB_CYBER_TEST_B and LAB_CYBER_TEST_C.

Classroom Discussion: Guide students through the mechanics of IEEE 802.11 beacon management frames and why unauthenticated broadcast signals cannot inherently guarantee trust.

♿ Accessibility & Inclusion Standards
Photosensitive Epilepsy Safety: Zero flashing or strobing animations. The on-board LED matrix uses fixed, static frames.

Screen Reader Friendly: Accompanying HTML captive pages utilize strict semantic tags (<main>, <header>, <label for="...">) with aria-live regions.

Dyslexia Optimization: Web presentation templates feature increased line height (1.7), relaxed letter spacing, and sans-serif typefaces without justified margins.

🧹 Hardware Reset / Decommissioning
To immediately halt all radio broadcasts and return the Arduino UNO R4 WiFi to a neutral factory state:

Create a new, blank sketch in the Arduino IDE:

C++
void setup() {}
void loop() {}
Upload the sketch to the board.

Once flashing completes, all wireless subsystems are shut down, RAM is wiped, and the board is completely inert.

⚖️ Ethical & Legal Notice
This project is developed exclusively for educational, defensive, and classroom demonstration purposes.

Do not conduct tests against networks or devices without explicit authorization.

The sketches provided operate in local Access Point (AP) mode on low-power radio channels and do not perform de-authentication or packet-injection attacks.

📄 License
Distributed under the MIT License. See LICENSE for further details.
