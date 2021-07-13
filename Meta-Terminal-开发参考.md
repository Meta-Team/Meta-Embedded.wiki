[Meta-Terminal](https://github.com/Meta-Team/Meta-Terminal)
 是一个使用 MATLAB 编写的辅助 Meta-Infantry 的可视化工具，用于调参、配置等。以下列出目前支持的通讯协议（Protocols）和曾经被用于 Unit Test 的命令（Commands）。

Protocol 以字符串为基础，基本格式为：
* 以 `!` 开头，Meta-Terminal 会处理这些信息而不显示到内嵌终端窗口中
* 以 `,` 分割字段，其中首个字段除了 `!` 以外还有一或多个字母用于表示信息类型。

以下列出的协议说明均为其原始用途，但这些协议可以被其他用途复用。例如拨弹电机调参可以复用云台调参的协议（即“伪装”成云台电机），只需要保持字段数量、格式不变即可。如有多余字段，可空出。而命令（Commands）亦可根据需求自定义。

# Gimbal Parameter Adjustment
## Protocols
```
!g... Gimbal feedback
!gy   Gimbal yaw feedback
!gp   Gimbal yaw feedback
```

```cpp
printf("!gy,%u,%.2f,%.2f,%.2f,%.2f,%d,%d" SHELL_NEWLINE_STR,
       SYSTIME,
       actual_angle[YAW], target_angle[YAW],
       actual_velocity[YAW], target_v[YAW],
       actual_current[YAW], target_current[YAW]);

printf("!gp,%u,%.2f,%.2f,%.2f,%.2f,%d,%d" SHELL_NEWLINE_STR,
       SYSTIME,
       actual_angle[PITCH], target_angle[PITCH],
       actual_velocity[PITCH], target_v[PITCH],
       actual_current[PITCH], target_current[PITCH]);
```

```
!d...  Gimbal disabled
!dy... Gimbal yaw disabled
!dp... Gimbal pitch disabled 
!d*A   Gimbal yaw/pitch disabled because of exceed max angle
!d*a   Gimbal yaw/pitch disabled because of exceed min angle
!d*v   Gimbal yaw/pitch disabled because of exceed max (absolute) velocity
!d*c   Gimbal yaw/pitch disabled because of exceed max (absolute) current
```

```
!p... Gimbal parameters related
!ps   Gimbal PID parameters set success
!pe   Gimbal PID parameters set error
```

## Commands
```cpp
/**
 * @brief set enabled states of yaw and pitch motors
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_enable(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 2 || (*argv[0] != '0' && *argv[0] != '1') || (*argv[1] != '0' && *argv[1] != '1')) {
        shellUsage(chp, "g_enable yaw(0/1) pitch(0/1)");
        return;
    }
    motor_enabled[YAW] = *argv[0] - '0';
    motor_enabled[PITCH] = *argv[1] - '0';
}

/**
 * @brief set enabled state of friction wheels
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_enable_fw(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 1 || (*argv[0] != '0' && *argv[0] != '1')) {
        shellUsage(chp, "g_enable_fw 0/1");
        return;
    }
    if (*argv[0] == '1') {
        Shoot::set_friction_wheels(0.8);
    } else {
        Shoot::set_friction_wheels(0);
    }
    Shoot::send_gimbal_currents();
}

/**
 * @brief set feedback enable states
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_enable_feedback(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 2 || (*argv[0] != '0' && *argv[0] != '1') || (*argv[1] != '0' && *argv[1] != '1')) {
        shellUsage(chp, "g_enable_fb yaw(0/1) pitch(0/1)");
        return;
    }
    gimbalFeedbackThread.enable_yaw_feedback = *argv[0] - '0';
    gimbalFeedbackThread.enable_pitch_feedback = *argv[1] - '0';
}


/**
 * @brief set front_angle_raw with current actual angle
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_fix_front_angle(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "g_fix");
        return;
    }
    Gimbal::feedback[YAW].reset_front_angle();
    Gimbal::feedback[PITCH].reset_front_angle();

//    chprintf(chp, "!f" SHELL_NEWLINE_STR);
}

void _cmd_gimbal_clear_i_out() {
    for (int i = 0; i < 2; i++) {
        Gimbal::v2i_pid[i].clear_i_out();
        Gimbal::a2v_pid[i].clear_i_out();
    }
}

/**
 * @brief set target velocity of yaw and pitch and disable pos_to_v_pid
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_set_target_velocities(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 2) {
        shellUsage(chp, "g_set_v yaw_velocity pitch_velocity");
        return;
    }

    target_v[YAW] = Shell::atof(argv[0]);
    target_v[PITCH] = Shell::atof(argv[1]);
    _cmd_gimbal_clear_i_out();

    enable_a2v_pid = false;
}

/**
 * @brief set target angle of yaw and pitch and enable pos_to_v_pid
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_gimbal_set_target_angle(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 2) {
        shellUsage(chp, "g_set_angle yaw_angle pitch_angle");
        return;
    }

    target_angle[YAW] = Shell::atof(argv[0]);
    target_angle[PITCH] = Shell::atof(argv[1]);
    _cmd_gimbal_clear_i_out();

    enable_a2v_pid = true;
}

/**
 * @brief set pid parameters
 * @param chp
 * @param argc
 * @param argv
 */
void cmd_gimbal_set_parameters(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 7) {
        shellUsage(chp, "g_set_params yaw(0)/pitch(1) angle_to_v(0)/v_to_i(0) ki kp kd i_limit out_limit");
        chprintf(chp, "!pe" SHELL_NEWLINE_STR);  // echo parameters error
        return;
    }

    Gimbal::pid_params_t yaw_a2v_params = Gimbal::a2v_pid[YAW].get_parameters();
    Gimbal::pid_params_t yaw_v2i_params = Gimbal::v2i_pid[YAW].get_parameters();
    Gimbal::pid_params_t pitch_a2v_params = Gimbal::a2v_pid[PITCH].get_parameters();
    Gimbal::pid_params_t pitch_v2i_params = Gimbal::v2i_pid[PITCH].get_parameters();

    Gimbal::pid_params_t *p = nullptr;
    if (*argv[0] == '0' && *argv[1] == '0') p = &yaw_a2v_params;
    else if (*argv[0] == '0' && *argv[1] == '1') p = &yaw_v2i_params;
    else if (*argv[0] == '1' && *argv[1] == '0') p = &pitch_a2v_params;
    else if (*argv[0] == '1' && *argv[1] == '1') p = &pitch_v2i_params;
    else {
        chprintf(chp, "!pe" SHELL_NEWLINE_STR);  // echo parameters error
        return;
    }

    *p = {Shell::atof(argv[2]),
          Shell::atof(argv[3]),
          Shell::atof(argv[4]),
          Shell::atof(argv[5]),
          Shell::atof(argv[6])};

    Gimbal::change_pid_params(yaw_a2v_params, yaw_v2i_params, pitch_a2v_params, pitch_v2i_params);

    chprintf(chp, "!ps" SHELL_NEWLINE_STR); // echo parameters set
}

/**
 * @brief helper function for cmd_gimbal_echo_parameters()
 */
static inline void _cmd_gimbal_echo_parameters(BaseSequentialStream *chp, Gimbal::pid_params_t p) {
    chprintf(chp, "%f %f %f %f %f" SHELL_NEWLINE_STR, p.kp, p.ki, p.kd, p.i_limit, p.out_limit);
}

/**
 * @brief echo pid parameters
 * @param chp
 * @param argc
 * @param argv
 */
void cmd_gimbal_echo_parameters(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "g_echo_params");
        return;
    }

    chprintf(chp, "yaw angle_to_v:   ");
    _cmd_gimbal_echo_parameters(chp, Gimbal::a2v_pid[YAW].get_parameters());
    chprintf(chp, "yaw v_to_i:       ");
    _cmd_gimbal_echo_parameters(chp, Gimbal::v2i_pid[YAW].get_parameters());
    chprintf(chp, "pitch angle_to_v: ");
    _cmd_gimbal_echo_parameters(chp, Gimbal::a2v_pid[PITCH].get_parameters());
    chprintf(chp, "pitch v_to_i:     ");
    _cmd_gimbal_echo_parameters(chp, Gimbal::v2i_pid[PITCH].get_parameters());
}

// Command lists for gimbal controller test and adjustments
ShellCommand gimbalCotrollerCommands[] = {
        {"g_enable",      cmd_gimbal_enable},
        {"g_enable_fb",   cmd_gimbal_enable_feedback},
        {"g_fix",         cmd_gimbal_fix_front_angle},
        {"g_set_v",       cmd_gimbal_set_target_velocities},
        {"g_set_angle",   cmd_gimbal_set_target_angle},
        {"g_set_params",  cmd_gimbal_set_parameters},
        {"g_echo_params", cmd_gimbal_echo_parameters},
        {"g_enable_fw",   cmd_gimbal_enable_fw},
        {nullptr,         nullptr}
};
```

# Chassis Parameter Adjustment
## Protocols
```
!c...  Chassis
!cv    Chassis velocity feedback
!cp... Chassis parameter setting related
!cps   Chassis parameter setting success
!cpe   Chassis parameter setting failed
!ce    Chassis run end
```

```cpp
printf("!cv,%u,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f" SHELL_NEWLINE_STR,
       SYSTIME,
       Chassis::feedback[0].actual_velocity, Chassis::target_velocity[0],
       Chassis::feedback[1].actual_velocity, Chassis::target_velocity[1],
       Chassis::feedback[2].actual_velocity, Chassis::target_velocity[2],
       Chassis::feedback[3].actual_velocity, Chassis::target_velocity[3]);
```

## Commands
```cpp
/**
 * @brief set chassis controller target
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_chassis_set_target(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 4) {
        shellUsage(chp, "c_set_target vx(mm/s) vy(mm/s) w(deg/s, + for ccw) test_time(ms)");
        return;
    }

    target_vx = Shell::atof(argv[0]);
    target_vy = Shell::atof(argv[1]);
    target_w = Shell::atof(argv[2]);

    test_end_time = TIME_I2MS(chVTGetSystemTime()) + (time_msecs_t) Shell::atoi(argv[3]);

}

/**
 * @brief set chassis common PID params
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_chassis_set_parameters(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 5) {
        shellUsage(chp, "c_set_params ki kp kd i_limit out_limit");
        chprintf(chp, "!cpe" SHELL_NEWLINE_STR);  // echo chassis parameters error
        return;
    }


    Chassis::change_pid_params({Shell::atof(argv[0]),
                                Shell::atof(argv[1]),
                                Shell::atof(argv[2]),
                                Shell::atof(argv[3]),
                                Shell::atof(argv[4])});
    for (int i = 0; i < Chassis::MOTOR_COUNT; i++) {
        Chassis::pid[i].clear_i_out();
    }
    chprintf(chp, "!cps" SHELL_NEWLINE_STR); // echo chassis parameters set
}

/**
 * @brief echo chassis PID parameters
 * @param chp
 * @param argc
 * @param argv
 */
static void cmd_chassis_echo_parameters(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "c_echo_params");
        return;
    }
    Chassis::pid_params_t p = Chassis::pid[0].get_parameters();  // all PID params should be the same
    chprintf(chp, "Chassis PID: %f %f %f %f %f" SHELL_NEWLINE_STR, p.kp, p.ki, p.kd, p.i_limit, p.out_limit);
}

// Shell commands to control the chassis
ShellCommand chassisCommands[] = {
        {"c_set_params",  cmd_chassis_set_parameters},
        {"c_set_target",  cmd_chassis_set_target},
        {"c_echo_params", cmd_chassis_echo_parameters},
        {nullptr,         nullptr}
};
```

# AHRS Visualization
## Protocal
```
!a  AHRS angle feedback
```

```cpp
printf("!a,%.4f,%.4f,%.4f" SHELL_NEWLINE_STR,
       angle.x, angle.y, angle.z);
```

## Commands
```cpp
void cmd_echo_gyro_bias(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "echo_bias");
        return;
    }

    chprintf(chp, "gyro_bias.x = %f" SHELL_NEWLINE_STR, ahrs.gyro_bias.x);
    chprintf(chp, "gyro_bias.y = %f" SHELL_NEWLINE_STR, ahrs.gyro_bias.y);
    chprintf(chp, "gyro_bias.z = %f" SHELL_NEWLINE_STR, ahrs.gyro_bias.z);
}


ShellCommand ahrsShellCommands[] = {
        {"echo_bias", cmd_echo_gyro_bias},
        {nullptr,     nullptr}
};
```

# Operator Setting
## Protocol
```
!s... Operator setting echo
!sg   Operator gimbal setting echo
!sc   Operator chassis setting echo
!ss   Operator shoot setting echo
!so   Operator setting apply OK
!se   Operator setting apply error
```
## Commands
```cpp
void gimbal_get_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "s_get_gimbal");
        return;
    }
    chprintf(chp, "!sg,%f,%f,%f,%f,%f,%f,%f,%f",
             User::gimbal_pc_yaw_sensitivity[0], User::gimbal_pc_yaw_sensitivity[1], User::gimbal_pc_yaw_sensitivity[2],
             User::gimbal_pitch_max_angle, User::gimbal_pitch_min_angle,
             User::gimbal_pc_pitch_sensitivity[0], User::gimbal_pc_pitch_sensitivity[1],
             User::gimbal_pc_pitch_sensitivity[2]);
}

void gimbal_set_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    if (argc != 8) {
        shellUsage(chp, "s_set_gimbal (8 arguments)");
        chprintf(chp, "!se");
        return;
    }
    User::gimbal_pc_yaw_sensitivity[0] = Shell::atof(argv[0]);
    User::gimbal_pc_yaw_sensitivity[1] = Shell::atof(argv[1]);
    User::gimbal_pc_yaw_sensitivity[2] = Shell::atof(argv[2]);
    User::gimbal_pitch_max_angle = Shell::atof(argv[3]);
    User::gimbal_pitch_min_angle = Shell::atof(argv[4]);
    User::gimbal_pc_pitch_sensitivity[0] = Shell::atof(argv[5]);
    User::gimbal_pc_pitch_sensitivity[1] = Shell::atof(argv[6]);
    User::gimbal_pc_pitch_sensitivity[2] = Shell::atof(argv[7]);

    chprintf(chp, "!so");
}

void chassis_get_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "s_get_chassis");
        return;
    }
    chprintf(chp, "!sc,%f,%f,%f,%f,%f,%c",
             User::chassis_v_forward, User::chassis_v_backward, User::chassis_v_left_right,
             User::chassis_pc_shift_ratio, User::chassis_pc_ctrl_ratio,
             Remote::key2char(User::chassis_dodge_switch));
}

void chassis_set_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    if (argc != 6) {
        shellUsage(chp, "s_set_chassis (6 arguments)");
        chprintf(chp, "!se");
        return;
    }

    User::chassis_v_forward = Shell::atof(argv[0]);
    User::chassis_v_backward = Shell::atof(argv[1]);
    User::chassis_v_left_right = Shell::atof(argv[2]);
    User::chassis_pc_shift_ratio = Shell::atof(argv[3]);
    User::chassis_pc_ctrl_ratio = Shell::atof(argv[4]);
    User::chassis_dodge_switch = Remote::char2key(argv[5][0]);

    chprintf(chp, "!so");
}

void shoot_get_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    (void) argv;
    if (argc != 0) {
        shellUsage(chp, "s_get_shoot");
        return;
    }
    chprintf(chp, "!ss,%f,%f,%f,%f,%c",
             User::shoot_launch_left_count, User::shoot_launch_right_count,
             User::shoot_launch_speed,
             User::shoot_common_duty_cycle,
             Remote::key2char(User::shoot_fw_switch));
}

void shoot_set_config(BaseSequentialStream *chp, int argc, char *argv[]) {
    if (argc != 5) {
        shellUsage(chp, "s_set_shoot (5 arguments)");
        chprintf(chp, "!se");
        return;
    }

    User::shoot_launch_left_count = Shell::atof(argv[0]);
    User::shoot_launch_right_count = Shell::atof(argv[1]);
    User::shoot_launch_speed = Shell::atof(argv[2]);
    User::shoot_common_duty_cycle = Shell::atof(argv[3]);
    User::shoot_fw_switch = Remote::char2key(Shell::atof(argv[4]));

    chprintf(chp, "!so");
}

ShellCommand mainProgramCommands[] = {
        {"s_get_gimbal", gimbal_get_config},
        {"s_set_gimbal", gimbal_set_config},
        {"s_get_chassis", chassis_get_config},
        {"s_set_chassis", chassis_set_config},
        {"s_get_shoot", shoot_get_config},
        {"s_set_shoot", shoot_set_config},
        {nullptr,         nullptr}
};
```
