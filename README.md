import turtle
import random
import time
import csv
from collections import deque

# Warehouse "trailer" setup: 20x10 grid (simplified trailer interior)
WIDTH, HEIGHT = 600, 300
GRID_SIZE = 30

# Robot starts at entrance (left side)
ROBOT_POS = [0, HEIGHT // 2]
OBSTACLE_DENSITY = 0.3  # Packages/obstacles to unload

class WarehouseRobot:
    def __init__(self):
        self.screen = turtle.Screen()
        self.screen.setup(WIDTH, HEIGHT)
        self.screen.bgcolor("lightgray")
        self.screen.title("Pickle-Inspired Warehouse Robot Unloader Simulator")
        self.screen.tracer(0)  # Smooth animation
        
        # Robot turtle (blue square)
        self.robot = turtle.Turtle()
        self.robot.shape("square")
        self.robot.color("blue")
        self.robot.shapesize(0.8)
        self.robot.penup()
        
        # Sensor range visualization (green circle)
        self.sensor = turtle.Turtle()
        self.sensor.shape("circle")
        self.sensor.color("green")
        self.sensor.shapesize(0.3)
        self.sensor.penup()
        self.sensor.hideturtle()
        
        self.obstacles = []
        self.unloaded = 0
        self.total_obstacles = 0
        self.path_history = deque(maxlen=100)  # Log path for testing
        self.log_file = "robot_test_log.csv"
        
    def generate_obstacles(self):
        """Random packages in trailer (brown boxes)"""
        self.obstacles = []
        self.total_obstacles = 0
        grid_w, grid_h = WIDTH // GRID_SIZE, HEIGHT // GRID_SIZE
        for x in range(1, grid_w):
            for y in range(grid_h):
                if random.random() < OBSTACLE_DENSITY:
                    obs_x, obs_y = x * GRID_SIZE, y * GRID_SIZE + GRID_SIZE // 2
                    obs = turtle.Turtle()
                    obs.shape("square")
                    obs.color("brown")
                    obs.shapesize(0.7)
                    obs.penup()
                    obs.goto(obs_x - WIDTH//2, obs_y - HEIGHT//2)
                    obs.hideturtle()
                    self.obstacles.append((obs_x - WIDTH//2, obs_y - HEIGHT//2, obs))
                    self.total_obstacles += 1
    
    def sensor_scan(self, pos):
        """Simulate robot sensors: Detect obstacles in 60px range"""
        obstacles_in_range = []
        for ox, oy, _ in self.obstacles:
            dist = ((pos[0] - ox)**2 + (pos[1] - oy)**2)**0.5
            if dist < 60:
                obstacles_in_range.append((ox, oy))
        return obstacles_in_range
    
    def move_forward(self, steps=GRID_SIZE):
        """Move robot, avoid collisions, log data"""
        x, y = self.robot.xcor(), self.robot.ycor()
        new_x = x + steps * 0.8  # Slight angle for realism
        
        # Sensor check ahead
        ahead_pos = [new_x, y]
        nearby_obs = self.sensor_scan(ahead_pos)
        
        if nearby_obs:
            # Avoid: Turn slightly up/down randomly
            self.robot.left(random.choice([-30, 30]))
            new_y = y + random.choice([-10, 10])
        else:
            new_y = y
        
        # Boundary check (trailer walls)
        new_x = max(-WIDTH//2 + 20, min(WIDTH//2 - 20, new_x))
        new_y = max(-HEIGHT//2 + 20, min(HEIGHT//2 - 20, new_y))
        
        self.robot.goto(new_x, new_y)
        self.path_history.append((new_x, new_y, len(nearby_obs)))
        
        # "Unload" if touching obstacle (remove it)
        for i, (ox, oy, obs_t) in enumerate(self.obstacles):
            dist = ((new_x - ox)**2 + (new_y - oy)**2)**0.5
            if dist < 25:
                obs_t.goto(1000, 1000)  # "Unload" - hide offscreen
                self.unloaded += 1
                del self.obstacles[i]
                break
        
        self.update_sensor_viz(new_x, new_y)
        self.log_data(new_x, new_y, len(nearby_obs))
    
    def update_sensor_viz(self, x, y):
        """Flash sensor range"""
        self.sensor.goto(x, y)
        self.sensor.showturtle()
        self.screen.update()
        time.sleep(0.1)
        self.screen.update()
    
    def log_data(self, x, y, obs_count):
        """Log test data like real robot telemetry"""
        with open(self.log_file, 'a', newline='') as f:
            writer = csv.writer(f)
            if f.tell() == 0:  # Header
                writer.writerow(['Timestamp', 'X', 'Y', 'Obstacles_Detected'])
            writer.writerow([time.time(), x, y, obs_count])
    
    def run_simulation(self, steps=50):
        self.generate_obstacles()
        self.robot.goto(ROBOT_POS[0] - WIDTH//2, ROBOT_POS[1] - HEIGHT//2)
        
        for _ in range(steps):
            self.move_forward()
            self.screen.update()
            time.sleep(0.2)
        
        self.success_rate = (self.unloaded / self.total_obstacles * 100) if self.total_obstacles else 0
        print(f"Simulation Complete!\nUnloaded: {self.unloaded}/{self.total_obstacles} ({self.success_rate:.1f}%)\nLog: {self.log_file}\nPath length: {len(self.path_history)}")
        
        # Hold screen open
        self.screen.exitonclick()
    
    def cleanup(self):
        self.screen.bye()

# Run the sim!
if __name__ == "__main__":
    robot = WarehouseRobot()
    try:
        robot.run_simulation()
    finally:
        robot.cleanup()
# Warehouse Robot Unloader Simulator 🦾

A simple Python simulator for testing autonomous robots unloading truck trailers – **inspired by Pickle Robot Co. and UPS logistics automation**.

## Demo Video/GIF
![Robot in action](demo.gif)  <!-- Add your screen recording here -->

## Features
- **2D Warehouse Visualization**: Trailer grid with random "packages" (brown boxes).
- **Robot Behaviors**: Moves forward, uses "sensors" to detect/avoid obstacles, "unloads" by proximity.
- **Realistic Testing**: Logs position, sensor data to CSV (like robot telemetry).
- **Metrics**: Success rate, path history for analysis.
- **No Dependencies**: Pure Python (turtle, random, csv).

## Quick Run
1. `python main.py`
2. Watch the blue robot unload the trailer!
3. Check `robot_test_log.csv` for data.

## Relevance to Robotics Jobs
- Simulates **Pickle Robot's truck-unloading tech** (autonomous nav, sensor fusion).
- Transferable from **UPS ops/CNC**: Precision movement, data logging, troubleshooting.
- **Portfolio Stats**: 50+ steps, variable success (test different densities).

## Enhancements (Next Steps)
- Add A* pathfinding.
- Integrate ROS (TurtleBot sim).
- ML obstacle prediction (scikit-learn).

Built by Bryan Cohoon | [Resume](link-to-your-resume) | [LinkedIn](your-linkedin)
__pycache__/
*.pyc
robot_test_log.csv  # Ignore sim logs
