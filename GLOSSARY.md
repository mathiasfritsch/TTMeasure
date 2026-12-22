# Return-Board Steering

Measuring each incoming table tennis ball with a phone camera and tilting a return board so the ball comes back at a target height.

## Language

**Return board**:
The board the ball bounces back from, tilted by a servo around one axis.
_Avoid_: returnboard, returnbot, robot, rebound board

**Tilt angle**:
The angle of the return board around its single axis, as set by the servo.
_Avoid_: board angle, servo angle (when the board's angle is meant)

**Shot**:
One ball's flight through the camera's field of view toward the return board.
_Avoid_: stroke, ball (when one flight is meant)

**Shot measurement**:
The horizontal speed, vertical angle and topspin of one shot.
_Avoid_: ball data, reading

**Vertical angle**:
The direction of the shot in the vertical plane: the ratio of vertical to horizontal speed.
_Avoid_: direction, z angle

**Topspin**:
The ball's rotation rate around the lateral axis, in revolutions per second. Always forward-rotating in this setup.
_Avoid_: spin (when only the topspin component is meant)

**Steering**:
Turning a shot measurement into a tilt angle and sending it to the return board.
_Avoid_: control, aiming

**Safe return**:
A returned ball that clears the net and lands on the player's half of the table.
_Avoid_: good return, hit

**Net clearance**:
The vertical gap between the returned ball and the top of the net as the ball crosses it. Lower is better, as long as the return stays safe.
_Avoid_: return height, height over net
