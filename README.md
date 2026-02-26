# --- ADD THIS TO YOUR CODE FOR REPLAY & LBW ---
replay_frames = []
show_replay = False

def check_lbw(ball_x, ball_y, hit):
    if not hit and 680 < ball_y < 720:
        if 390 < ball_x < 410: # Stumps range
            return True
    return False

def show_third_umpire_logic():
    global show_replay
    screen.fill((0,0,0))
    msg = font.render("THIRD UMPIRE: CHECKING LBW...", True, WHITE)
    screen.blit(msg, (WIDTH//2 - 100, HEIGHT//2))
    pygame.display.flip()
    pygame.time.delay(2000)
    return "OUT"

# Logic inside main loop:
if is_bowled:
    # Save frames for replay
    replay_frames.append((ball_x, ball_y))
    if len(replay_frames) > 100: replay_frames.pop(0)
    
    # LBW Check
    if check_lbw(ball_x, ball_y, False):
        decision = show_third_umpire_logic()
        print(f"Decision: {decision}")
        wickets += 1
        is_bowled = False
