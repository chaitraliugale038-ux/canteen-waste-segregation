[18:32, 17/12/2026] Chaitrali Ugale: #include <Servo.h>

// Pin Definitions
const int IR_SENSOR_PIN = 2;        // IR obstacle sensor (detects waste)
const int MOISTURE_PIN  = A0;       // Soil moisture / raindrop sensor
const int SERVO_PIN     = 9;        // Servo motor signal pin

// Calibration Settings
const int MOISTURE_THRESHOLD = 500; // Lower value = wetter (adjust after testing)

// 120-Degree Sweep Angles (Centered at 90°)
// Total range: 150° - 30° = 120°
const int NEUTRAL_ANGLE = 90;       // Flat / resting position
const int WET_ANGLE     = 30;       // Tilts 60° left for Wet waste
const int DRY_ANGLE     = 150;      // Tilts 60° right for Dry waste

Servo flapServo;

void setup() {
  Serial.begin(9600);
  pinMode(IR_SENSOR_PIN, INPUT);
  
  flapServo.attach(SERVO_PIN);
  flapServo.write(NEUTRAL_ANGLE);   // Start at neutral position
  delay(1000);
  
  Serial.println("Smart Waste Segregation System Ready...");
}

void loop() {
  // Most IR modules output LOW when an object is detected
  int wasteDetected = digitalRead(IR_SENSOR_PIN);

  if (wasteDetected == LOW) {
    Serial.println("Waste detected! Checking moisture...");
    delay(1000); // Wait 1 second for waste to settle on the sensor

    // Take an average of 5 readings for accuracy
    int moistureSum = 0;
    for (int i = 0; i < 5; i++) {
      moistureSum += analogRead(MOISTURE_PIN);
      delay(50);
    }
    int moistureValue = moistureSum / 5;

    Serial.print("Moisture Reading: ");
    Serial.println(moistureValue);

    // Classify and rotate servo
    if (moistureValue < MOISTURE_THRESHOLD) {
      Serial.println("Result: WET WASTE -> Rotating to Wet Bin");
      flapServo.write(WET_ANGLE);
    } else {
      Serial.println("Result: DRY WASTE -> Rotating to Dry Bin");
      flapServo.write(DRY_ANGLE);
    }

    delay(2000); // Hold tilt so waste drops into the bin

    // Return to neutral position
    flapServo.write(NEUTRAL_ANGLE);
    delay(1500); // Cooldown before next detection
  }
}
[23:19, 17/12/2026] Maharudra Bhange WCE AIML: Motor bigdly
