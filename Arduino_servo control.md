#include <Servo.h>

Servo fanServo;

// =================================
// ALLY FAN - HARDWARE CONFIGURATION
// =================================

const int SERVO_PIN = 9;

// Preliminary servo calibration
const int REST_ANGLE = 90;
const int PULL_ANGLE = 129;

// Movement timing in milliseconds
const int STEP_DELAY = 15;
const int PULL_TIME = 400;
const int RELEASE_TIME = 800;

// =================================
// FAN SETTINGS
// =================================

enum FanState {
  FAN_OFF = 0,
  FAN_LOW = 1,
  FAN_MEDIUM = 2,
  FAN_HIGH = 3
};

// Unknown until manually synchronized
int currentState = -1;

const char* stateNames[] = {
  "OFF",
  "LOW",
  "MEDIUM",
  "HIGH"
};

// =================================
// ONE COMPLETE CHAIN PULL
// =================================

void pullChain() {

  // Gradually extend the chain
  for (int angle = REST_ANGLE;
       angle <= PULL_ANGLE;
       angle++) {

    fanServo.write(angle);
    delay(STEP_DELAY);
  }

  delay(PULL_TIME);

  // Release the chain back to zero
  for (int angle = PULL_ANGLE;
       angle >= REST_ANGLE;
       angle--) {

    fanServo.write(angle);
    delay(STEP_DELAY);
  }

  delay(RELEASE_TIME);

  // Advance to the next fan setting
  currentState = (currentState + 1) % 4;

  Serial.print("Estimated fan state: ");
  Serial.println(stateNames[currentState]);
}

// =================================
// CALCULATE REQUIRED PULLS
// =================================

void setFanSpeed(int targetState) {

  if (currentState < 0) {
    Serial.println("Synchronize fan first: SYNC0");
    return;
  }

  int pulls = (targetState - currentState + 4) % 4;

  Serial.print("Required pulls: ");
  Serial.println(pulls);

  for (int i = 0; i < pulls; i++) {

    Serial.print("Executing pull ");
    Serial.println(i + 1);

    pullChain();
  }

  Serial.print("Estimated final setting: ");
  Serial.println(stateNames[currentState]);
}

// =================================
// INITIALIZATION
// =================================

void setup() {

  Serial.begin(115200);
  Serial.setTimeout(100);

  fanServo.write(REST_ANGLE);
  fanServo.attach(SERVO_PIN);

  delay(1000);

  Serial.println("ALLY FAN READY");
  Serial.println("Manually set fan to OFF");
  Serial.println("Then enter SYNC0");
  Serial.println("0 = OFF");
  Serial.println("1 = LOW");
  Serial.println("2 = MEDIUM");
  Serial.println("3 = HIGH");
}

// =================================
// RECEIVE COMMANDS
// =================================

void loop() {

  if (Serial.available() > 0) {

    String command = Serial.readStringUntil('\n');

    command.trim();
    command.toUpperCase();

    if (command == "SYNC0") {
      currentState = FAN_OFF;
      Serial.println("Synchronized to OFF");
    }

    else if (command == "0" || command == "OFF") {
      setFanSpeed(FAN_OFF);
    }

    else if (command == "1" || command == "LOW") {
      setFanSpeed(FAN_LOW);
    }

    else if (command == "2" || command == "MEDIUM") {
      setFanSpeed(FAN_MEDIUM);
    }

    else if (command == "3" || command == "HIGH") {
      setFanSpeed(FAN_HIGH);
    }

    else {
      Serial.println("Invalid command");
    }
  }
}
