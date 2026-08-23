проверка работоспособности 
1. запуск самого брокера
docker run -d --name mqtt-test --platform linux/arm64 \
  -p 1883:1883 -p 19010:9001 mqtt-broker-ha:arm64
2. запуск publisher который пишет одно сообщение в топик 
docker run --rm --network host eclipse-mosquitto:2 \
  mosquitto_pub -h 127.0.0.1 -p 18830 -u homeassistant -P "1234" \
  -t test/topic -m "hello" -d
example:
 test/topic -m "new message" -d
Client null sending CONNECT
Client (null) received CONNACK (0)
Client null sending PUBLISH (d0, q0, r0, m1, 'test/topic', ... (11 bytes))
Client null sending DISCONNECT

3. запуск subscriber на чтение всех топиков
docker run --rm --network host eclipse-mosquitto:2  
 mosquitto_sub -h 127.0.0.1 -p 1883 -u homeassistant -P "1234"  
  -t '#' -v
test/topic hello-retained
another/topic new message


4. запуск  subscriber на чтение одного топика
docker run --rm --network host eclipse-mosquitto:2   mosquitto_sub -h 127.0.0.1 -p 1883 -u homeassistant -P "1234"   -t 'test/topic' -v
