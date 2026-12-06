## Hi there 👋

<!--
**elliotalderson0101/elliotalderson0101** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
import math
import time
import numpy as np
import pygame
from PIL import Image, ImageDraw, ImageFilter, ImageFont

W, H = 640, 960
CELL_W, CELL_H = 5, 6
GRID_W, GRID_H = W // CELL_W, 88
PIX_W, PIX_H = GRID_W * 2, GRID_H * 4
FPS = 30
BPM = 125
BEAT = 60.0 / BPM
ROWS_SHOWN = 23
ASPECT_Y = 1.5 / 2.5

BG_DARK  = (7, 4, 18)
PURPLE   = np.array([108.0, 42.0, 228.0], dtype=np.float32)
LILAC    = np.array([205.0, 145.0, 255.0], dtype=np.float32)
SPECULAR = np.array([255.0, 235.0, 255.0], dtype=np.float32)
RED      = np.array([255.0, 28.0, 55.0], dtype=np.float32)
PINK     = np.array([255.0, 65.0, 125.0], dtype=np.float32)
ORANGE   = np.array([255.0, 135.0, 35.0], dtype=np.float32)
YELLOW   = np.array([255.0, 230.0, 85.0], dtype=np.float32)

Y_GRID, X_GRID = np.mgrid[0:PIX_H, 0:PIX_W].astype(np.float32)

BRAILLE_BITS = np.array([
    [0x01, 0x08],
    [0x02, 0x10],
    [0x04, 0x20],
    [0x40, 0x80],
], dtype=np.uint8)

DISPLAY_CODE = [
    "    col = PURPLE + (LILAC - PURPLE)*(light*near)[..., None]",
    "    col = col + (c(1.0, 0.85, 1.0) - col)*(0.35*light**3*near)[..., None",
    "    # each line is a raised, glossy ridge: bright along the top, darker",
    "    # highlight just off centre where the light catches it",
    "    q = np.clip((f - 0.5)/0.30, -1, 1)",
    "    ridge = np.sqrt(1 - q*q)",
    "    gloss = np.exp(-((q - 0.35)/0.18)**2)",
    "    col = col*(0.30 + 0.85*ridge)[..., None] + c(1.0, 0.92, 1.0)*(0.45*g",
    "    col = col*(1 - line*done*sheen)[..., None]",
    "    # the one red line, running down to the ball, then going orange and",
    "    mine = smooth((0.40 - np.abs(w - wb)*K)/0.08)",
    "    line = np.maximum(line, mine*(Y < BALL[1])*done)",
    "    above = Y < BALL[1]",
    "    trail = PINK + (ORANGE - PINK)*smooth((Y - BALL[1] - 80)/200)[..., N",
    "    trail = trail + (YELLOW - trail)*smooth((Y - BALL[1] - 300)/200)[...",
    "    red = np.where(above[..., None], RED, trail)",
    "    beat = t/BEAT % 1",
    "    pulse = 0.75 + 0.55*np.exp(-beat*5)*(1.6 if int(t/BEAT) % 4 == 0 els",
    "    # the purple lines are a skin on top of something molten. behind the",
    "    col = col*(1 - mine[..., None]) + red*(mine*done*pulse*1.3)[..., Non",
    "    # in the narrow channel it leaves red right behind it, going orange",
    "    # the lines either side crowd right up to it",
    "    gap = smooth((chan - np.abs(across - wander))/0.25)",
]

def smooth(x):
    x = np.clip(x, 0.0, 1.0)
    return x * x * (3.0 - 2.0 * x)

def apply_bloom(im, radius=5.5, gain=0.82):
    base = np.asarray(im, dtype=np.float32)
    glow = np.asarray(im.filter(ImageFilter.GaussianBlur(radius)), dtype=np.float32)
    return Image.fromarray(np.clip(base + glow * gain, 0, 255).astype(np.uint8))

def render_braille_layer(lum, rgb, font):
    layer = Image.new("RGB", (GRID_W * CELL_W, GRID_H * CELL_H), BG_DARK)
    draw = ImageDraw.Draw(layer)
    blocks_lum = lum.reshape(GRID_H, 4, GRID_W, 2).swapaxes(1, 2)
    blocks_rgb = rgb.reshape(GRID_H, 4, GRID_W, 2, 3).swapaxes(1, 2)

    active = blocks_lum > 0.22
    codes = 0x2800 + np.sum(active * BRAILLE_BITS[None, None, :, :], axis=(2, 3))
    avg_rgb = blocks_rgb.mean(axis=(2, 3)).astype(np.uint8)

    active_y, active_x = np.nonzero(codes != 0x2800)
    for gy, gx in zip(active_y.tolist(), active_x.tolist()):
        draw.text((gx * CELL_W, gy * CELL_H), chr(int(codes[gy, gx])), fill=tuple(avg_rgb[gy, gx].tolist()), font=font)
    return layer
def compute_frame(t):
    beats = int(t / BEAT)
    beat_pos = (t / BEAT) % 1.0
    pulse = 0.85 + 0.55 * math.exp(-beat_pos * 5.0) * (1.45 if beats % 4 == 0 else 1.0)

    bx = PIX_W * 0.63 + 2.0 * math.sin(t * 1.2)
    by = PIX_H * 0.61 + 2.5 * math.cos(t * 1.2)
    R = 31.0

    dx = X_GRID - bx
    dy = (Y_GRID - by) * ASPECT_Y
    ang = 0.48
    ca, sa = math.cos(ang), math.sin(ang)

    along = dx * sa + dy * ca
    across = dx * ca - dy * sa
    r = np.hypot(across, along) + 1e-6

    above = along < 0
    reach = np.maximum(np.where(above, r, np.hypot(across, along * 1.85)), R)
    clear = across * (1.0 - (R / reach) ** 2)
    push = 1.18 * (clear - across)

    dy_wake = np.maximum(0.0, along)
    wander = (
        8.5 * np.sin(dy_wake * 0.24 - t * 7.5)
        + 4.0 * np.sin(dy_wake * 0.52 - t * 12.0)
        + 2.2 * np.cos(dy_wake * 0.85 - t * 15.0)
    ) * smooth(dy_wake / 12.0)

    dist_chan = across - wander
    crowd = np.exp(-((dist_chan / 22.0) ** 2)) * (~above).astype(np.float32) * wander * 0.65

    K = 0.165
    w = across + push - crowd
    flow = along - t * 18.0

    n = np.floor(w * K)
    h1 = (np.sin(n * 12.9898) * 43758.5453) % 1.0
    h2 = (np.sin(n * 78.233) * 12341.371) % 1.0
    lam = 14.0 + h2 * 18.0

    wiggle_amount = smooth((along + 4.0) / 25.0) * np.exp(-((dist_chan / 42.0) ** 2)) * 0.42
    line_wiggle = (
        np.sin(2.0 * math.pi * flow / lam + 2.0 * math.pi * h1)
        + 0.45 * np.sin(2.0 * math.pi * flow / (lam * 0.5) + 2.0 * math.pi * h2)
    ) * wiggle_amount

    lane = w * K + line_wiggle
    f = lane - np.floor(lane)

    line = smooth(f / 0.16) * (1.0 - smooth((f - 0.76) / 0.24))
    q = np.clip((f - 0.50) / 0.30, -1.0, 1.0)
    ridge = np.sqrt(np.maximum(0.0, 1.0 - q * q))
    gloss = np.exp(-(((q - 0.35) / 0.18) ** 2))

    near = smooth(1.0 - r / 120.0)
    col = PURPLE + (LILAC - PURPLE) * (0.25 + 0.55 * near)[..., None]
    col = col + (np.array([255.0, 215.0, 255.0]) - col) * (0.35 * near)[..., None]
    col = col * (0.30 + 0.85 * ridge)[..., None] + SPECULAR * (0.45 * gloss)[..., None]
    col = col * line[..., None]

    mine = (np.abs(n) < 0.5).astype(np.float32) * line * above.astype(np.float32)
    chan_width = 3.2 + dy_wake * 0.045
    molten_core = smooth((chan_width - np.abs(dist_chan)) / 1.8) * (~above).astype(np.float32)

    t1 = smooth((along - 12.0) / 35.0)
    t2 = smooth((along - 38.0) / 35.0)
    trail = PINK + (ORANGE - PINK) * t1[..., None]
    trail = trail + (YELLOW - trail) * t2[..., None]
    red_or_trail = np.where(above[..., None], RED, trail)

    col = col * (1.0 - mine[..., None]) + red_or_trail * (mine * pulse * 1.35)[..., None]
    col = col * (1.0 - molten_core[..., None] * 0.85) + red_or_trail * (molten_core * pulse * 1.3)[..., None]

    edge_glow = np.exp(-((dist_chan / 12.0) ** 2)) * (~above).astype(np.float32) * line
    col = col + red_or_trail * (edge_glow * 0.55 * pulse)[..., None]
    lum = np.clip(line * 0.90 + mine * 0.5 + molten_core * 0.95, 0.0, 1.0)

    # ---- الكرة الفضية المعدنية اللامعة (Chrome Silver Sphere) ----
    sphere = r < R
    sz = np.sqrt(np.maximum(0.0, R ** 2 - r ** 2)) / R
    sx, sy = dx / R, dy / R

    # إضاءة معدنية عالية التباين + بريق فضي ساطع
    diffuse = np.clip(-sx * 0.65 - sy * 0.60 + sz * 0.80, 0.0, 1.0)
    specular = (diffuse ** 5) * 0.95
    # انعكاسات خطوط الكروم المنحنية على سطح الكرة الفضية
    chrome_bands = 0.5 + 0.5 * np.sin((sy * 13.0 + sx * 2.2 - sz * 3.5) * 2.5)
    # إضاءة حافة خفيفة (Rim Light) لإبراز استدارة الكرة الفضية
    rim = (1.0 - sz) ** 2.2 * 0.45

    silver_val = np.clip(0.14 + diffuse * 0.65 + specular + chrome_bands * 0.28 + rim, 0.08, 1.0)
    lum = np.where(sphere, silver_val, lum)

    # تدرج فضي نقي (أبيض ثلجي في المناطق الساطعة ورمادي معدني بارد في الظلال)
    sphere_rgb = np.stack([
        silver_val * 246.0,
        silver_val * 248.0,
        np.clip(silver_val * 255.0 + 10.0, 0, 255)
    ], axis=-1)
    col = np.where(sphere[..., None], sphere_rgb, col)

    return lum, np.clip(col, 0, 255)

def load_fonts():
    for f in ["C:/Windows/Fonts/seguisym.ttf", "DejaVuSansMono.ttf"]:
        try:
            fa = ImageFont.truetype(f, 10)
            break
        except Exception:
            fa = ImageFont.load_default()
    for f in ["C:/Windows/Fonts/consola.ttf", "Consolas", "Courier New"]:
        try:
            fc = ImageFont.truetype(f, 11)
            fh = ImageFont.truetype(f, 14)
            break
        except Exception:
            fc = fh = ImageFont.load_default()
    return fa, fc, fh

def main():
    pygame.init()
    screen = pygame.display.set_mode((W, H))
    pygame.display.set_caption("currents.py - ascii.in.motion")
    clock = pygame.time.Clock()
    fa, fc, fh = load_fonts()
    t0 = time.time()

    running = True
    while running:
        for e in pygame.event.get():
            if e.type == pygame.QUIT or (e.type == pygame.KEYDOWN and e.key == pygame.K_ESCAPE):
                running = False

        t = time.time() - t0
        beats = int(t / BEAT)
        lum, rgb = compute_frame(t)
        art = apply_bloom(render_braille_layer(lum, rgb, fa))

        frame = Image.new("RGB", (W, H), BG_DARK)
        draw = ImageDraw.Draw(frame)
        draw.line([(0, 8), (W, 8)], fill=(110, 55, 220), width=2)
        draw.text((24, 22), f"{BPM} bpm   bar {(beats // 4) + 1}  beat {(beats % 4) + 1}", fill=(240, 240, 255), font=fh)
        draw.text((W - 180, 22), "ascii.in.motion", fill=(240, 240, 255), font=fh)
        frame.paste(art, (0, 52))

        draw.text((24, 585), "lines 62   let it happen", fill=(235, 235, 250), font=fh)
        bp = abs(math.sin(((t / BEAT) % 1.0) * math.pi))
        for i in range(44):
            bh = int(4 + 18 * min(1.0, abs(math.sin(t * 7.5 + i * 0.45)) * (0.45 + 0.65 * bp)))
            draw.rectangle([24 + i * 13, 623 - bh, 28 + i * 13, 623], fill=(255, 130, 50) if i > 35 else (195, 175, 255))

        draw.text((24, 631), "currents.py", fill=(165, 170, 205), font=fc)
        for row, line in enumerate(DISPLAY_CODE[:ROWS_SHOWN]):
            y = 651 + row * 12
            sel = (126 + row == 135)
            if sel:
                draw.text((6, y), ">", fill=(255, 200, 90), font=fc)
            draw.text((20, y), f"{126 + row:3d}", fill=(255, 200, 90) if sel else (95, 100, 145), font=fc)
            draw.text((52, y), line[:68], fill=(145, 165, 215) if line.strip().startswith("#") else (240, 244, 255), font=fc)

        screen.blit(pygame.image.fromstring(frame.tobytes(), frame.size, frame.mode), (0, 0))
        pygame.display.flip()
        clock.tick(FPS)
    pygame.quit()

if __name__ == "__main__":
    main()
