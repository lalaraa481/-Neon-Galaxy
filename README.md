# -Neon-Galaxy
<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Neon Galaxy ✦</title>

<style>

* {

    margin: 0;

    padding: 0;

    box-sizing: border-box;

}

html, body {

    width: 100%;

    height: 100%;

    overflow: hidden;

    background: #03030b;

}

canvas {

    width: 100%;

    height: 100%;

    display: block;

}

</style>

</head>

<body>

<canvas id="galaxy"></canvas>

<script>

const canvas = document.getElementById("galaxy");

const ctx = canvas.getContext("2d");

const TILT = 0.45;

let W, H, SCALE;

let particles = [];

let stars = [];

let rotation = 0;

function resize() {

    const dpr = window.devicePixelRatio || 1;

    W = window.innerWidth;

    H = window.innerHeight;

    canvas.width = W * dpr;

    canvas.height = H * dpr;

    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    SCALE = Math.min(W / 780, H / 480);

    createGalaxy();

}

function gaussian(mean, deviation) {

    let u = 0, v = 0;

    while (!u) u = Math.random();

    while (!v) v = Math.random();

    return mean + deviation *

        Math.sqrt(-2 * Math.log(u)) *

        Math.cos(2 * Math.PI * v);

}

function glow(h, v = 1) {

    h = ((h % 1) + 1) % 1;

    const i = Math.floor(h * 6);

    const f = h * 6 - i;

    const p = v * 0.3;

    const q = v * (1 - 0.7 * f);

    const t = v * (1 - 0.7 * (1 - f));

    let r, g, b;

    switch (i % 6) {

        case 0: r=v; g=t; b=p; break;

        case 1: r=q; g=v; b=p; break;

        case 2: r=p; g=v; b=t; break;

        case 3: r=p; g=q; b=v; break;

        case 4: r=t; g=p; b=v; break;

        case 5: r=v; g=p; b=q; break;

    }

    return `rgb(${r*255},${g*255},${b*255})`;

}

function place(x, y) {

    y *= 0.55;

    const c = Math.cos(TILT);

    const s = Math.sin(TILT);

    return {

        x: x * c - y * s,

        y: x * s + y * c

    };

}

function addParticle(x, y, size, color, alpha=1) {

    const p = place(x, y);

    particles.push({

        x: p.x,

        y: p.y,

        size,

        color,

        alpha

    });

}

function createGalaxy() {

    particles = [];

    stars = [];

    // Stars

    for (let i = 0; i < 140; i++) {

        const x = Math.floor(Math.random() * 771) - 385;

        const y = Math.floor(Math.random() * 471) - 235;

        stars.push({

            x, y,

            size: Math.floor(Math.random() * 3) + 1

        });

    }

    // Cosmic dust

    for (let i = 0; i < 700; i++) {

        const r = gaussian(0, 120);

        const a = Math.random() * Math.PI * 2;

        addParticle(

            r * Math.cos(a),

            r * Math.sin(a),

            Math.floor(Math.random() * 3) + 2,

            glow(0.7, 0.3)

        );

    }

    // Spiral arms

    for (let i = 0; i < 900; i++) {

        for (let k = 0; k < 4; k++) {

            const d = i / 900;

            const a = k * Math.PI / 2 + d * 5.5;

            const r = 10 + d * 290;

            const s = 4 + d * 26;

            const x = r * Math.cos(a) + gaussian(0, s);

            const y = r * Math.sin(a) + gaussian(0, s);

            const hue = 0.13 - d * 0.55;

            const v = 0.6 + Math.random() * 0.4;

            const size = Math.floor(Math.random() * 3) + 2;

            addParticle(x, y, size, glow(hue, v));

        }

    }

    // Bright galaxy core

    for (let i = 0; i < 260; i++) {

        const r = gaussian(0, 26);

        const a = Math.random() * Math.PI * 2;

        addParticle(

            r * Math.cos(a),

            r * Math.sin(a),

            Math.floor(Math.random() * 4) + 2,

            glow(0.12)

        );

    }

    // Sparkles

    for (let i = 0; i < 40; i++) {

        const r = gaussian(0, 150);

        const a = Math.random() * Math.PI * 2;

        addParticle(

            r * Math.cos(a),

            r * Math.sin(a),

            Math.floor(Math.random() * 4) + 5,

            "#ffffff"

        );

    }

}

function draw() {

    ctx.clearRect(0, 0, W, H);

    const cx = W / 2;

    const cy = H / 2;

    // Background stars

    ctx.fillStyle = "white";

    for (const star of stars) {

        const p = place(star.x, star.y);

        ctx.globalAlpha = 0.4 + Math.random() * 0.6;

        ctx.beginPath();

        ctx.arc(

            cx + p.x * SCALE,

            cy + p.y * SCALE,

            star.size * SCALE,

            0,

            Math.PI * 2

        );

        ctx.fill();

    }

    ctx.globalAlpha = 1;

    // Galaxy particles

    ctx.globalCompositeOperation = "lighter";

    for (const p of particles) {

        const angle = rotation;

        const x = p.x * Math.cos(angle) - p.y * Math.sin(angle);

        const y = p.x * Math.sin(angle) + p.y * Math.cos(angle);

        const px = cx + x * SCALE;

        const py = cy + y * SCALE;

        ctx.globalAlpha = p.alpha;

        ctx.fillStyle = p.color;

        ctx.shadowBlur = p.size * SCALE * 4;

        ctx.shadowColor = p.color;

        ctx.beginPath();

        ctx.arc(

            px,

            py,

            Math.max(0.5, p.size * SCALE),

            0,

            Math.PI * 2

        );

        ctx.fill();

    }

    // Glowing center

    ctx.globalAlpha = 1;

    ctx.shadowBlur = 0;

    const radius = 26 * SCALE;

    const gradient = ctx.createRadialGradient(

        cx, cy, 0,

        cx, cy, radius * 2.5

    );

    gradient.addColorStop(0, "#fff3c4");

    gradient.addColorStop(0.15, "rgba(255,230,190,0.8)");

    gradient.addColorStop(0.4, "rgba(255,150,100,0.25)");

    gradient.addColorStop(1, "rgba(255,100,100,0)");

    ctx.fillStyle = gradient;

    ctx.beginPath();

    ctx.arc(cx, cy, radius * 2.5, 0, Math.PI * 2);

    ctx.fill();

    ctx.globalCompositeOperation = "source-over";

    rotation += 0.00015;

    requestAnimationFrame(draw);

}

window.addEventListener("resize", resize);

resize();

draw();

</script>

</body>

</html>
