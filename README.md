import time

def traffic_light():
    while True:
        # Red Light
        print("\n====================")
        print("🔴 RED LIGHT")
        print("Action: STOP")
        print("====================")
        time.sleep(5)

        # Green Light
        print("\n====================")
        print("🟢 GREEN LIGHT")
        print("Action: GO")
        print("====================")
        time.sleep(5)

        # Yellow Light
        print("\n====================")
        print("🟡 YELLOW LIGHT")
        print("Action: SLOW DOWN")
        print("====================")
        time.sleep(2)

try:
    print("Traffic Light Simulation Started")
    traffic_light()
except KeyboardInterrupt:
    print("\nTraffic Light Simulation Stopped")
