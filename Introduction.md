## **Maidstone Hackspace Open Source Lasertag Project**

This is a test page

`void printData(uint16_t TEAM, uint16_t PLAYER, uint16_t DAMAGE) {`
  `ledTime = millis();`
  `digitalWrite(13, HIGH);`
  `digitalWrite(12, HIGH);`
  `Serial.print("Hit by Player ");`
  `Serial.print(PLAYER+1);`
  `Serial.print(" from the ");`
  `Serial.print(teamTable[TEAM]);`
  `Serial.print(" team for ");`
  `Serial.print(damageTable[DAMAGE]);`
  `Serial.println(" Damage.");`
`}`

