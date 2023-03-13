``'

#include <webots/robot.h>
#include <webots/motor.h>
#include <stdio.h>

#define MAX_SPEED 6.28 // Maximum motor speed

// Motor devices and names
WbDeviceTag left_motor, right_motor;
const char *left_motor_name = "left wheel motor";
const char *right_motor_name = "right wheel motor";

// Motor control functions
void set_left_motor_speed(double speed) {
    wb_motor_set_velocity(left_motor, speed);
}

void set_right_motor_speed(double speed) {
    wb_motor_set_velocity(right_motor, speed);
}

// Movement functions
void go_forward() {
    set_left_motor_speed(MAX_SPEED);
    set_right_motor_speed(MAX_SPEED);
}

void go_backward() {
    set_left_motor_speed(-MAX_SPEED);
    set_right_motor_speed(-MAX_SPEED);
}

int main(int argc, char **argv) {
    wb_robot_init(); // Initialize the robot

    // Initialize motor devices
    left_motor = wb_robot_get_device(left_motor_name);
    right_motor = wb_robot_get_device(right_motor_name);
    wb_motor_set_position(left_motor, INFINITY);
    wb_motor_set_position(right_motor, INFINITY);

    // Go forward for 3 seconds
    go_forward();
    wb_robot_step(3000);

    // Go backward for 3 seconds
    go_backward();
    wb_robot_step(3000);

    wb_robot_cleanup(); // Cleanup the robot resources
    return 0;
}

