`/*`
`Assignment for MTEC2250 and MTEC2280`
 `*/`

`const int led0 = 13;`

`const int led1 = 12;`

`const int led2 = 11;`


`// the setup function runs once when you press reset or power the board`

`void setup() {`

  `// initialize digital pin 13 as an output.`

  `Serial.begin(9600);`

  `pinMode(led0, OUTPUT);`

  `pinMode(led1, OUTPUT);`

  `pinMode(led2, OUTPUT);`

`}`

`// the loop function runs over and over again forever`

`void loop() {`

  `Serial.println("Red");`

  `digitalWrite(led0, HIGH);`

  `digitalWrite(led1, LOW);`

  `digitalWrite(led2, LOW);`

  `delay(1000);`
  
  `Serial.println("Yellow");`

  `digitalWrite(led0, LOW);`

  `digitalWrite(led1, HIGH);`

  `digitalWrite(led2, LOW);`

  `delay(1000); `

  `Serial.println("Green");`

  `digitalWrite(led0, LOW);`

  `digitalWrite(led1, LOW);`

  `digitalWrite(led2, HIGH);`

  `delay(1000);`

`}`

![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Red%20Small.jpg)
![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Yellow%20Small.jpg)
![](https://raw.githubusercontent.com/CChiu2/MTEC2250/master/Green%20Small.jpg)