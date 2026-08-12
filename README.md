import pygame
import sys
import random
import math

pygame.init()

# =========================================================
# WINDOW
# =========================================================

WIDTH = 1200
HEIGHT = 750

screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("BCA TECH QUIZ GAME")

clock = pygame.time.Clock()

# =========================================================
# COLORS
# =========================================================

BLACK = (5, 5, 15)
DARK_BLUE = (8, 15, 40)
BLUE = (30, 120, 255)
LIGHT_BLUE = (80, 190, 255)
RED = (230, 40, 60)
LIGHT_RED = (255, 90, 100)
WHITE = (245, 245, 255)
GRAY = (150, 160, 180)
GREEN = (40, 230, 120)
YELLOW = (255, 210, 60)
PURPLE = (160, 70, 255)

# =========================================================
# FONTS
# =========================================================

FONT_TITLE = pygame.font.SysFont("arial", 42, bold=True)
FONT_BIG = pygame.font.SysFont("arial", 34, bold=True)
FONT_MEDIUM = pygame.font.SysFont("arial", 25, bold=True)
FONT_NORMAL = pygame.font.SysFont("arial", 21)
FONT_SMALL = pygame.font.SysFont("arial", 17)

# =========================================================
# LOGIN INFORMATION
# =========================================================

# You can change these IDs and passwords.

USER_ID = "student"
USER_PASSWORD = "1234"

ADMIN_ID = "admin"
ADMIN_PASSWORD = "admin123"

# =========================================================
# QUESTIONS - 20 BCA QUESTIONS
# =========================================================

questions = [
    {
        "question": "What does CPU stand for?",
        "options": [
            "Central Processing Unit",
            "Computer Processing User",
            "Central Program Utility",
            "Computer Personal Unit"
        ],
        "answer": 0
    },

    {
        "question": "Which language is widely used for Artificial Intelligence?",
        "options": [
            "HTML",
            "Python",
            "CSS",
            "XML"
        ],
        "answer": 1
    },

    {
        "question": "What does RAM stand for?",
        "options": [
            "Read Access Memory",
            "Random Access Memory",
            "Rapid Application Memory",
            "Run Access Module"
        ],
        "answer": 1
    },

    {
        "question": "Which data structure follows FIFO?",
        "options": [
            "Stack",
            "Tree",
            "Queue",
            "Graph"
        ],
        "answer": 2
    },

    {
        "question": "Which language is mainly used to structure web pages?",
        "options": [
            "HTML",
            "Python",
            "C++",
            "SQL"
        ],
        "answer": 0
    },

    {
        "question": "What does SQL stand for?",
        "options": [
            "Simple Query Language",
            "Structured Query Language",
            "System Query Logic",
            "Standard Question Language"
        ],
        "answer": 1
    },

    {
        "question": "Which device connects computers to a network?",
        "options": [
            "Monitor",
            "Router",
            "Keyboard",
            "Printer"
        ],
        "answer": 1
    },

    {
        "question": "Which one is an operating system?",
        "options": [
            "Linux",
            "Python",
            "Oracle",
            "HTML"
        ],
        "answer": 0
    },

    {
        "question": "Which memory is volatile?",
        "options": [
            "ROM",
            "Hard Disk",
            "RAM",
            "SSD"
        ],
        "answer": 2
    },

    {
        "question": "What is the brain of the computer?",
        "options": [
            "Monitor",
            "CPU",
            "Keyboard",
            "Printer"
        ],
        "answer": 1
    },

    {
        "question": "Which protocol is used for secure web communication?",
        "options": [
            "HTTP",
            "FTP",
            "HTTPS",
            "SMTP"
        ],
        "answer": 2
    },

    {
        "question": "Which of these is a programming language?",
        "options": [
            "Python",
            "Google",
            "Windows",
            "Chrome"
        ],
        "answer": 0
    },

    {
        "question": "What does IP stand for in networking?",
        "options": [
            "Internet Protocol",
            "Internal Program",
            "Internet Program",
            "Information Protocol"
        ],
        "answer": 0
    },

    {
        "question": "Which device is used to print documents?",
        "options": [
            "Scanner",
            "Printer",
            "Router",
            "CPU"
        ],
        "answer": 1
    },

    {
        "question": "Which one is a database management system?",
        "options": [
            "MySQL",
            "HTML",
            "CSS",
            "Python"
        ],
        "answer": 0
    },

    {
        "question": "What does GUI stand for?",
        "options": [
            "Graphical User Interface",
            "General User Internet",
            "Graphic Utility Input",
            "General Utility Interface"
        ],
        "answer": 0
    },

    {
        "question": "Which storage device uses flash memory?",
        "options": [
            "SSD",
            "Floppy Disk",
            "CD",
            "Tape"
        ],
        "answer": 0
    },

    {
        "question": "Which technology is used for wireless networking?",
        "options": [
            "Wi-Fi",
            "USB",
            "HDMI",
            "VGA"
        ],
        "answer": 0
    },

    {
        "question": "What is the full form of URL?",
        "options": [
            "Uniform Resource Locator",
            "Universal Read Link",
            "User Resource Location",
            "Uniform Router Link"
        ],
        "answer": 0
    },

    {
        "question": "Which one is NOT a programming language?",
        "options": [
            "Java",
            "Python",
            "C++",
            "Google Chrome"
        ],
        "answer": 3
    }
]

# =========================================================
# GAME VARIABLES
# =========================================================

state = "LOGIN"

login_type = "USER"

user_id_input = ""
password_input = ""

active_field = "id"

current_question = 0
selected_answer = -1
answered = False

score = 0

logged_user = ""

timer = 20

results = []

# =========================================================
# BACKGROUND OBJECTS
# =========================================================

background_objects = []

for i in range(18):

    background_objects.append({
        "type": random.choice(
            ["cpu", "computer", "mouse", "printer", "keyboard"]
        ),
        "x": random.randint(50, WIDTH - 100),
        "y": random.randint(50, HEIGHT - 100),
        "speed": random.uniform(0.3, 1.0),
        "size": random.randint(35, 70),
        "direction": random.choice([-1, 1])
    })

# =========================================================
# DRAW TEXT
# =========================================================

def draw_text(text, font, color, x, y, center=False):

    image = font.render(text, True, color)

    if center:
        rect = image.get_rect(center=(x, y))
        screen.blit(image, rect)
    else:
        screen.blit(image, (x, y))


# =========================================================
# TECHNICAL BACKGROUND
# =========================================================

def draw_background():

    screen.fill(BLACK)

    # Blue gradient-like bands
    for y in range(HEIGHT):

        r = int(5 + (y / HEIGHT) * 12)
        g = int(5 + (y / HEIGHT) * 10)
        b = int(25 + (y / HEIGHT) * 35)

        pygame.draw.line(
            screen,
            (r, g, b),
            (0, y),
            (WIDTH, y)
        )

    # Grid
    for x in range(0, WIDTH, 50):
        pygame.draw.line(
            screen,
            (15, 35, 75),
            (x, 0),
            (x, HEIGHT),
            1
        )

    for y in range(0, HEIGHT, 50):
        pygame.draw.line(
            screen,
            (15, 35, 75),
            (0, y),
            (WIDTH, y),
            1
        )

    # Moving red/blue lights
    time = pygame.time.get_ticks() / 1000

    for i in range(10):

        x = (math.sin(time * 0.5 + i) * 500) + 600
        y = (math.cos(time * 0.7 + i) * 250) + 375

        pygame.draw.circle(
            screen,
            (30, 50, 100),
            (int(x), int(y)),
            35
        )

    # Draw technical objects

    for obj in background_objects:

        obj["y"] += obj["speed"] * obj["direction"]

        if obj["y"] < 20 or obj["y"] > HEIGHT - 20:
            obj["direction"] *= -1

        x = int(obj["x"])
        y = int(obj["y"])
        size = obj["size"]

        if obj["type"] == "cpu":

            pygame.draw.rect(
                screen,
                (25, 40, 70),
                (x, y, size, size),
                2
            )

            pygame.draw.rect(
                screen,
                (20, 100, 180),
                (x + 10, y + 10, size - 20, size - 20),
                2
            )

            pygame.draw.circle(
                screen,
                BLUE,
                (x + size // 2, y + size // 2),
                8
            )

        elif obj["type"] == "computer":

            pygame.draw.rect(
                screen,
                (30, 40, 65),
                (x, y, size + 20, size),
                2
            )

            pygame.draw.line(
                screen,
                LIGHT_BLUE,
                (x + size // 2, y + size),
                (x + size // 2, y + size + 15),
                3
            )

        elif obj["type"] == "mouse":

            pygame.draw.ellipse(
                screen,
                (45, 55, 80),
                (x, y, size // 2, size)
            )

            pygame.draw.line(
                screen,
                RED,
                (x + size // 4, y + 8),
                (x + size // 4, y + size // 2),
                2
            )

        elif obj["type"] == "printer":

            pygame.draw.rect(
                screen,
                (45, 50, 75),
                (x, y, size + 15, size // 2),
                2
            )

            pygame.draw.rect(
                screen,
                (180, 190, 210),
                (x + 10, y + 15, size - 5, 20),
                1
            )

        elif obj["type"] == "keyboard":

            pygame.draw.rect(
                screen,
                (40, 45, 70),
                (x, y, size + 25, size // 2),
                2
            )

            for k in range(5):

                pygame.draw.line(
                    screen,
                    BLUE,
                    (x + 8 + k * 10, y + 10),
                    (x + 8 + k * 10, y + 20),
                    2
                )


# =========================================================
# PANEL
# =========================================================

def draw_panel(rect):

    pygame.draw.rect(
        screen,
        (8, 15, 35),
        rect,
        border_radius=20
    )

    pygame.draw.rect(
        screen,
        BLUE,
        rect,
        2,
        border_radius=20
    )

    pygame.draw.line(
        screen,
        RED,
        (rect.left + 20, rect.top),
        (rect.right - 20, rect.top),
        3
    )


# =========================================================
# LOGIN SCREEN
# =========================================================

def draw_login():

    draw_background()

    draw_text(
        "BCA TECH QUIZ",
        FONT_TITLE,
        WHITE,
        WIDTH // 2,
        65,
        True
    )

    draw_text(
        "LOGIN SYSTEM",
        FONT_MEDIUM,
        LIGHT_BLUE,
        WIDTH // 2,
        110,
        True
    )

    panel = pygame.Rect(
        350,
        150,
        500,
        470
    )

    draw_panel(panel)

    # Login mode buttons

    user_button = pygame.Rect(390, 180, 190, 50)
    admin_button = pygame.Rect(620, 180, 190, 50)

    pygame.draw.rect(
        screen,
        BLUE if login_type == "USER" else DARK_BLUE,
        user_button,
        border_radius=10
    )

    pygame.draw.rect(
        screen,
        RED if login_type == "ADMIN" else DARK_BLUE,
        admin_button,
        border_radius=10
    )

    draw_text(
        "USER LOGIN",
        FONT_NORMAL,
        WHITE,
        485,
        195,
        True
    )

    draw_text(
        "ADMIN LOGIN",
        FONT_NORMAL,
        WHITE,
        715,
        195,
        True
    )

    # User ID

    draw_text(
        "USER ID",
        FONT_SMALL,
        LIGHT_BLUE,
        410,
        260
    )

    id_box = pygame.Rect(410, 285, 380, 55)

    pygame.draw.rect(
        screen,
        (15, 25, 55),
        id_box,
        border_radius=8
    )

    pygame.draw.rect(
        screen,
        BLUE if active_field == "id" else GRAY,
        id_box,
        2,
        border_radius=8
    )

    draw_text(
        user_id_input,
        FONT_NORMAL,
        WHITE,
        425,
        300
    )

    # Password

    draw_text(
        "PASSWORD",
        FONT_SMALL,
        LIGHT_BLUE,
        410,
        365
    )

    password_box = pygame.Rect(410, 390, 380, 55)

    pygame.draw.rect(
        screen,
        (15, 25, 55),
        password_box,
        border_radius=8
    )

    pygame.draw.rect(
        screen,
        BLUE if active_field == "password" else GRAY,
        password_box,
        2,
        border_radius=8
    )

    hidden_password = "*" * len(password_input)

    draw_text(
        hidden_password,
        FONT_NORMAL,
        WHITE,
        425,
        405
    )

    # Login button

    login_button = pygame.Rect(
        480,
        480,
        240,
        60
    )

    pygame.draw.rect(
        screen,
        RED,
        login_button,
        border_radius=12
    )

    draw_text(
        "LOGIN",
        FONT_MEDIUM,
        WHITE,
        600,
        510,
        True
    )

    draw_text(
        "Default User: student / 1234",
        FONT_SMALL,
        GRAY,
        WIDTH // 2,
        565,
        True
    )

    draw_text(
        "Default Admin: admin / admin123",
        FONT_SMALL,
        GRAY,
        WIDTH // 2,
        590,
        True
    )


# =========================================================
# QUIZ SCREEN
# =========================================================

def draw_quiz():

    draw_background()

    # Header

    draw_text(
        "BCA TECH QUIZ",
        FONT_TITLE,
        WHITE,
        30,
        25
    )

    draw_text(
        "PLAYER: " + logged_user,
        FONT_NORMAL,
        GREEN,
        950,
        40
    )

    # Score

    draw_text(
        "SCORE: " + str(score),
        FONT_NORMAL,
        YELLOW,
        30,
        90
    )

    # Question counter

    draw_text(
        f"QUESTION {current_question + 1} / 20",
        FONT_NORMAL,
        LIGHT_BLUE,
        950,
        90
    )

    # Timer

    timer_color = GREEN

    if timer <= 5:
        timer_color = RED

    draw_text(
        "TIME: " + str(timer),
        FONT_BIG,
        timer_color,
        WIDTH // 2,
        105,
        True
    )

    # Main panel

    panel = pygame.Rect(
        200,
        145,
        800,
        540
    )

    draw_panel(panel)

    # Question

    question_text = questions[current_question]["question"]

    draw_text(
        question_text,
        FONT_MEDIUM,
        WHITE,
        WIDTH // 2,
        200,
        True
    )

    # Options

    option_y = 275

    for i, option in enumerate(
        questions[current_question]["options"]
    ):

        rect = pygame.Rect(
            270,
            option_y,
            660,
            65
        )

        color = (15, 35, 70)

        if selected_answer == i:

            if i == questions[current_question]["answer"]:

                color = GREEN

            else:

                color = RED

        pygame.draw.rect(
            screen,
            color,
            rect,
            border_radius=10
        )

        pygame.draw.rect(
            screen,
            BLUE,
            rect,
            2,
            border_radius=10
        )

        draw_text(
            f"{chr(65 + i)}. {option}",
            FONT_NORMAL,
            WHITE,
            295,
            option_y + 20
        )

        option_y += 80

    # Next button

    next_button = pygame.Rect(
        500,
        625,
        200,
        50
    )

    pygame.draw.rect(
        screen,
        BLUE,
        next_button,
        border_radius=10
    )

    draw_text(
        "NEXT",
        FONT_NORMAL,
        WHITE,
        600,
        650,
        True
    )


# =========================================================
# RESULT SCREEN
# =========================================================

def draw_result():

    draw_background()

    panel = pygame.Rect(
        300,
        100,
        600,
        550
    )

    draw_panel(panel)

    draw_text(
        "QUIZ COMPLETED!",
        FONT_TITLE,
        GREEN,
        WIDTH // 2,
        170,
        True
    )

    draw_text(
        logged_user,
        FONT_BIG,
        LIGHT_BLUE,
        WIDTH // 2,
        240,
        True
    )

    draw_text(
        "YOUR SCORE",
        FONT_MEDIUM,
        WHITE,
        WIDTH // 2,
        300,
        True
    )

    draw_text(
        f"{score} / 200",
        FONT_TITLE,
        YELLOW,
        WIDTH // 2,
        360,
        True
    )

    percentage = (score / 200) * 100

    draw_text(
        f"Percentage: {percentage:.1f}%",
        FONT_NORMAL,
        WHITE,
        WIDTH // 2,
        420,
        True
    )

    if percentage >= 80:

        message = "EXCELLENT! BCA TECH MASTER!"

    elif percentage >= 60:

        message = "VERY GOOD!"

    elif percentage >= 40:

        message = "GOOD TRY!"

    else:

        message = "KEEP LEARNING!"

    draw_text(
        message,
        FONT_MEDIUM,
        GREEN,
        WIDTH // 2,
        475,
        True
    )

    draw_text(
        "Press ENTER to return to login",
        FONT_SMALL,
        GRAY,
        WIDTH // 2,
        550,
        True
    )


# =========================================================
# ADMIN SCREEN
# =========================================================

def draw_admin():

    draw_background()

    draw_text(
        "ADMIN DASHBOARD",
        FONT_TITLE,
        RED,
        WIDTH // 2,
        70,
        True
    )

    panel = pygame.Rect(
        250,
        130,
        700,
        500
    )

    draw_panel(panel)

    draw_text(
        "PLAYER RESULTS",
        FONT_BIG,
        WHITE,
        WIDTH // 2,
        175,
        True
    )

    if len(results) == 0:

        draw_text(
            "No player has completed the quiz.",
            FONT_NORMAL,
            GRAY,
            WIDTH // 2,
            270,
            True
        )

    else:

        y = 250

        for result in results:

            text = (
                f"{result['user']}     "
                f"Score: {result['score']} / 200     "
                f"{result['percentage']:.1f}%"
            )

            draw_text(
                text,
                FONT_SMALL,
                WHITE,
                WIDTH // 2,
                y,
                True
            )

            y += 45

    draw_text(
        "Press ENTER to logout",
        FONT_SMALL,
        GRAY,
        WIDTH // 2,
        570,
        True
    )


# =========================================================
# RESET LOGIN
# =========================================================

def reset_login():

    global state
    global login_type
    global user_id_input
    global password_input
    global active_field
    global current_question
    global selected_answer
    global answered
    global score
    global logged_user
    global timer

    state = "LOGIN"

    login_type = "USER"

    user_id_input = ""
    password_input = ""

    active_field = "id"

    current_question = 0

    selected_answer = -1

    answered = False

    score = 0

    logged_user = ""

    timer = 20


# =========================================================
# LOGIN CHECK
# =========================================================

def check_login():

    global state
    global logged_user

    if login_type == "USER":

        if (
            user_id_input == USER_ID
            and password_input == USER_PASSWORD
        ):

            logged_user = user_id_input

            state = "QUIZ"

        else:

            print("Invalid User ID or Password")

    else:

        if (
            user_id_input == ADMIN_ID
            and password_input == ADMIN_PASSWORD
        ):

            state = "ADMIN"

        else:

            print("Invalid Admin ID or Password")


# =========================================================
# MAIN GAME LOOP
# =========================================================

running = True

last_timer_update = pygame.time.get_ticks()

while running:

    current_time = pygame.time.get_ticks()

    # Timer

    if state == "QUIZ" and not answered:

        if current_time - last_timer_update >= 1000:

            timer -= 1

            last_timer_update = current_time

            if timer <= 0:

                selected_answer = -1
                answered = True

    # Events

    for event in pygame.event.get():

        if event.type == pygame.QUIT:

            running = False

        # =============================================
        # LOGIN
        # =============================================

        if state == "LOGIN":

            if event.type == pygame.MOUSEBUTTONDOWN:

                x, y = event.pos

                # User button

                if 390 <= x <= 580 and 180 <= y <= 230:

                    login_type = "USER"

                    user_id_input = ""
                    password_input = ""

                # Admin button

                if 620 <= x <= 810 and 180 <= y <= 230:

                    login_type = "ADMIN"

                    user_id_input = ""
                    password_input = ""

                # ID box

                if 410 <= x <= 790 and 285 <= y <= 340:

                    active_field = "id"

                # Password box

                if 410 <= x <= 790 and 390 <= y <= 445:

                    active_field = "password"

                # Login

                if 480 <= x <= 720 and 480 <= y <= 540:

                    check_login()

            if event.type == pygame.KEYDOWN:

                if event.key == pygame.K_TAB:

                    if active_field == "id":

                        active_field = "password"

                    else:

                        active_field = "id"

                elif event.key == pygame.K_RETURN:

                    check_login()

                elif event.key == pygame.K_BACKSPACE:

                    if active_field == "id":

                        user_id_input = user_id_input[:-1]

                    else:

                        password_input = password_input[:-1]

                else:

                    if event.unicode.isprintable():

                        if active_field == "id":

                            if len(user_id_input) < 20:

                                user_id_input += event.unicode

                        else:

                            if len(password_input) < 20:

                                password_input += event.unicode

        # =============================================
        # QUIZ
        # =============================================

        elif state == "QUIZ":

            if event.type == pygame.MOUSEBUTTONDOWN:

                x, y = event.pos

                # Answer options

                option_y = 275

                for i in range(4):

                    rect = pygame.Rect(
                        270,
                        option_y,
                        660,
                        65
                    )

                    if rect.collidepoint(x, y):

                        if not answered:

                            selected_answer = i

                            answered = True

                            if (
                                i
                                == questions[current_question]["answer"]
                            ):

                                score += 10

                        break

                    option_y += 80

                # Next button

                next_button = pygame.Rect(
                    500,
                    625,
                    200,
                    50
                )

                if next_button.collidepoint(x, y):

                    if answered:

                        current_question += 1

                        if current_question >= 20:

                            percentage = (
                                score / 200
                            ) * 100

                            results.append({
                                "user": logged_user,
                                "score": score,
                                "percentage": percentage
                            })

                            state = "RESULT"

                        else:

                            selected_answer = -1

                            answered = False

                            timer = 20

                            last_timer_update = pygame.time.get_ticks()

        # =============================================
        # RESULT
        # =============================================

        elif state == "RESULT":

            if event.type == pygame.KEYDOWN:

                if event.key == pygame.K_RETURN:

                    reset_login()

        # =============================================
        # ADMIN
        # =============================================

        elif state == "ADMIN":

            if event.type == pygame.KEYDOWN:

                if event.key == pygame.K_RETURN:

                    reset_login()

    # =============================================
    # DRAW
    # =============================================

    if state == "LOGIN":

        draw_login()

    elif state == "QUIZ":

        draw_quiz()

    elif state == "RESULT":

        draw_result()

    elif state == "ADMIN":

        draw_admin()

    pygame.display.flip()

    clock.tick(60)


pygame.quit()
sys.exit()
