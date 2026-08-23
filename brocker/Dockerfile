FROM eclipse-mosquitto:2

COPY mosquitto.conf /mosquitto/config/mosquitto.conf
COPY passwd /mosquitto/config/passwd


RUN chown -R mosquitto:mosquitto /mosquitto/data /mosquitto/log && \
    chown mosquitto:mosquitto /mosquitto/config/passwd && \
    chmod 0700 /mosquitto/config/passwd

EXPOSE 1883 9001

CMD ["mosquitto", "-c", "/mosquitto/config/mosquitto.conf"]