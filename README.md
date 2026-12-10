<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#050407" />
  <title>¡Feliz cumpleaños!</title>
  <style>
    :root {
      color-scheme: dark;
      --ink: #fff0f4;
      --muted: #dfc5cf;
      --rose: #ce4265;
      --rose-dark: #9c294d;
      --leaf: #43856a;
      --leaf-light: #75ad79;
      --paper: rgba(19, 13, 23, 0.9);
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      overflow-x: hidden;
      padding: 32px 18px;
      color: var(--ink);
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(ellipse at 50% 32%, rgba(111, 38, 72, 0.22), transparent 42%),
        radial-gradient(circle at 12% 18%, rgba(81, 46, 99, 0.16), transparent 26%),
        #050407;
    }

    .card {
      width: min(100%, 900px);
      padding: clamp(26px, 5vw, 52px);
      overflow: hidden;
      text-align: center;
      background: var(--paper);
      border: 1px solid rgba(244, 179, 199, 0.2);
      border-radius: 30px;
      box-shadow: 0 24px 90px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 226, 236, 0.08);
      backdrop-filter: blur(12px);
    }

    .eyebrow {
      margin: 0 0 12px;
      color: var(--rose-dark);
      font: 700 0.76rem/1.4 Arial, sans-serif;
      letter-spacing: 0.24em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      color: #ffc0d0;
      font-size: clamp(2.4rem, 8vw, 5rem);
      font-weight: 500;
      line-height: 1.04;
    }

    .intro {
      max-width: 500px;
      margin: 16px auto 0;
      color: var(--muted);
      font: 1rem/1.7 Arial, sans-serif;
    }

    .garden {
      position: relative;
      width: min(100%, 590px);
      height: 440px;
      margin: 22px auto 0;
    }

    .glow {
      position: absolute;
      top: 24px;
      left: 50%;
      width: 250px;
      height: 250px;
      border-radius: 50%;
      background: rgba(229, 113, 141, 0.12);
      filter: blur(25px);
      transform: translateX(-50%);
      animation: breathe 4s ease-in-out infinite;
    }

    .stem {
      position: absolute;
      z-index: 1;
      top: auto;
      bottom: 45px;
      left: 50%;
      width: 7px;
      height: var(--stem-height, 320px);
      border-radius: 10px;
      background: linear-gradient(90deg, #347458, #77a977 55%, #3c765c);
      transform: translateX(-50%) rotate(var(--stem-angle, 0deg)) scaleY(0);
      transform-origin: 50% 100%;
      animation: grow-stem 1.1s var(--stem-delay, 1.3s) ease-out forwards;
    }

    .flower {
      position: absolute;
      z-index: 3;
      top: 54px;
      left: 50%;
      width: 150px;
      height: 150px;
      transform: translateX(-50%);
      animation: flower-arrive 0.7s 0.85s both;
    }

    .petal {
      position: absolute;
      top: 13px;
      left: 49px;
      width: 53px;
      height: 83px;
      border: 1px solid rgba(133, 34, 67, 0.16);
      border-radius: 52% 52% 46% 46%;
      background: linear-gradient(145deg, #f38aa0 3%, #d64d70 60%, #ad3158);
      box-shadow: inset 5px 5px 12px rgba(255, 218, 223, 0.48);
      opacity: 0;
      transform: rotate(var(--angle)) translateY(28px) scale(0.25);
      transform-origin: 50% 88%;
      animation: petal-open 0.85s var(--delay) cubic-bezier(0.2, 0.8, 0.25, 1) forwards;
    }

    .petal-inner {
      background: linear-gradient(145deg, #f5a0ae, #dc5b78 70%, #bd3b60);
    }

    .petal-center {
      top: 38px;
      left: 48px;
      width: 54px;
      height: 64px;
      border-color: rgba(133, 34, 67, 0.22);
      background: linear-gradient(145deg, #f8b1b8, #df5978 55%, #af3156);
      z-index: 2;
    }

    .rose-heart {
      position: absolute;
      z-index: 4;
      top: 67px;
      left: 67px;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #ffcfb3, #bd395c 76%);
      box-shadow: 0 0 15px rgba(255, 190, 170, 0.65);
      opacity: 0;
      animation: heart-appear 0.5s 2.45s ease-out forwards, heart-beat 2.2s 3s ease-in-out infinite;
    }

    .leaf {
      position: absolute;
      z-index: 2;
      display: grid;
      width: 246px;
      min-height: 65px;
      place-items: center;
      padding: 10px 24px;
      color: #173d30;
      background: linear-gradient(145deg, #a4ca8b, #70a879 55%, #4f906d);
      border: 1px solid rgba(40, 100, 67, 0.3);
      box-shadow: inset 0 2px 6px rgba(240, 255, 221, 0.42), 0 8px 18px rgba(61, 110, 75, 0.12);
      opacity: 0;
      font: 700 0.86rem/1.3 Arial, sans-serif;
      text-wrap: balance;
      transform: scale(0.12) rotate(var(--tilt));
      animation: leaf-open 0.75s var(--delay) cubic-bezier(0.18, 0.8, 0.25, 1) forwards;
    }

    .leaf::after {
      position: absolute;
      top: 50%;
      left: 12%;
      width: 76%;
      height: 1px;
      content: "";
      background: rgba(28, 91, 56, 0.28);
      transform: rotate(-4deg);
    }

    .leaf-left {
      right: calc(50% + 13px);
      border-radius: 100% 8% 100% 8%;
      transform-origin: 100% 50%;
    }

    .leaf-right {
      left: calc(50% + 13px);
      border-radius: 8% 100% 8% 100%;
      transform-origin: 0 50%;
    }

    .leaf span {
      position: relative;
      z-index: 1;
      max-width: 210px;
      text-shadow: 0 1px rgba(230, 255, 222, 0.55);
    }

    .leaf-one { top: 201px; }
    .leaf-two { top: 260px; }
    .leaf-three { top: 319px; }
    .leaf-four { top: 378px; }

    .leaf-one.leaf-left { --delay: 2.05s; --tilt: -7deg; }
    .leaf-two.leaf-right { --delay: 2.45s; --tilt: 7deg; }
    .leaf-three.leaf-left { --delay: 2.85s; --tilt: 7deg; }
    .leaf-four.leaf-right { --delay: 3.25s; --tilt: -7deg; }

    .ground {
      position: absolute;
      right: 14%;
      bottom: 1px;
      left: 14%;
      height: 20px;
      border-top: 2px solid rgba(74, 124, 84, 0.17);
      border-radius: 50%;
    }

    .signoff {
      margin: 15px 0 0;
      color: #91516a;
      font-size: 1.15rem;
      font-style: italic;
    }

    .replay {
      margin-top: 22px;
      padding: 12px 20px;
      color: #fffaf9;
      background: linear-gradient(135deg, #d65b7d, #913b75);
      border: 1px solid rgba(255, 207, 220, 0.3);
      border-radius: 999px;
      cursor: pointer;
      font: 700 0.9rem Arial, sans-serif;
      box-shadow: 0 0 22px rgba(209, 79, 125, 0.22);
      transition: background 180ms ease, transform 180ms ease;
    }

    .replay:hover {
      background: linear-gradient(135deg, #e87692, #a54b86);
      transform: translateY(-2px);
    }

    .replay:focus-visible {
      outline: 3px solid #e08da2;
      outline-offset: 3px;
    }

    @keyframes grow-stem {
      to { height: 258px; }
    }

    @keyframes petal-open {
      65% { opacity: 1; }
      to {
        opacity: 1;
        transform: rotate(var(--angle)) translateY(0) scale(1);
      }
    }

    @keyframes flower-arrive {
      from { opacity: 0; transform: translate(-50%, 18px) scale(0.72); }
      to { opacity: 1; transform: translate(-50%, 0) scale(1); }
    }

    @keyframes heart-appear {
      from { opacity: 0; transform: scale(0.2); }
      to { opacity: 1; transform: scale(1); }
    }

    @keyframes heart-beat {
      0%, 100% { scale: 1; }
      12% { scale: 1.16; }
      24% { scale: 1; }
      36% { scale: 1.1; }
      48% { scale: 1; }
    }

    @keyframes leaf-open {
      to { opacity: 1; transform: scale(1) rotate(var(--tilt)); }
    }

    @keyframes breathe {
      50% { opacity: 0.62; transform: translateX(-50%) scale(1.12); }
    }

    @media (max-width: 620px) {
      body { padding: 16px 10px; }
      .card { padding: 30px 14px; border-radius: 24px; }
      .garden {
        width: min(100%, 400px);
        height: 440px;
        margin-top: 16px;
      }
      .flower { top: 42px; }
      .leaf { width: min(43vw, 180px); min-height: 64px; padding: 8px 13px; font-size: 0.76rem; }
      .leaf-left { right: calc(50% + 10px); }
      .leaf-right { left: calc(50% + 10px); }
      .leaf span { max-width: 155px; }
      .leaf-one { top: 187px; }
      .leaf-two { top: 248px; }
      .leaf-three { top: 309px; }
      .leaf-four { top: 370px; }
    }

    @media (max-width: 360px) {
      .garden { height: 430px; }
      .leaf { width: 42vw; font-size: 0.7rem; }
      .leaf span { max-width: 130px; }
      .leaf-one { top: 185px; }
      .leaf-two { top: 244px; }
      .leaf-three { top: 303px; }
      .leaf-four { top: 362px; }
    }

    .card {
      position: relative;
      border-color: rgba(244, 179, 199, 0.2);
      box-shadow: 0 28px 90px rgba(0, 0, 0, 0.58), inset 0 1px 0 rgba(255, 226, 236, 0.08);
    }

    .card::before,
    .card::after {
      position: absolute;
      width: 170px;
      height: 170px;
      border: 1px solid rgba(255, 160, 190, 0.12);
      border-radius: 50%;
      content: "";
      pointer-events: none;
    }

    .card::before { top: -105px; left: -85px; }
    .card::after { right: -85px; bottom: -105px; }

    .garden {
      width: min(100%, 720px);
      height: 510px;
      margin-top: 12px;
      isolation: isolate;
    }

    .glow {
      top: 10px;
      width: 440px;
      height: 310px;
      background: radial-gradient(ellipse, rgba(247, 91, 137, 0.28), rgba(176, 63, 135, 0.1) 42%, transparent 72%);
      filter: blur(22px);
      opacity: 0;
      animation: glow-arrive 1.8s 1.2s ease-out forwards, breathe 4s 3s ease-in-out infinite;
    }

    .stem {
      z-index: 1;
      width: 8px;
      height: var(--stem-height, 320px);
      border-radius: 100% 100% 8px 8px;
      background: linear-gradient(90deg, #367253, #a4ca87 48%, #438362);
      transform: rotate(var(--stem-angle, 0deg));
      transform-origin: 50% 100%;
      animation-name: grow-stem;
      animation-delay: var(--stem-delay, 1.2s);
    }

    .stem-1 { --stem-angle: -26deg; --stem-delay: 1.3s; }
    .stem-2 { --stem-angle: -13deg; --stem-delay: 1.45s; }
    .stem-3 { --stem-angle: 0deg; --stem-delay: 1.6s; }
    .stem-4 { --stem-angle: 13deg; --stem-delay: 1.75s; }
    .stem-5 { --stem-angle: 26deg; --stem-delay: 1.9s; }

    .flower {
      z-index: 4;
      width: 150px;
      height: 150px;
      transform: translateX(-50%) scale(var(--rose-scale, 0.7));
      animation-name: flower-arrive;
      animation-delay: var(--flower-delay, 0.8s);
      filter: drop-shadow(0 0 20px rgba(255, 102, 151, 0.52)) drop-shadow(0 10px 12px rgba(124, 39, 68, 0.3));
    }

    .rose-1 { top: 38px; left: 30%; --rose-scale: 0.62; --flower-delay: 0.8s; }
    .rose-2 { top: 2px; left: 40%; --rose-scale: 0.7; --flower-delay: 0.95s; }
    .rose-3 { top: -14px; left: 50%; --rose-scale: 0.78; --flower-delay: 1.1s; }
    .rose-4 { top: 4px; left: 60%; --rose-scale: 0.7; --flower-delay: 1.25s; }
    .rose-5 { top: 40px; left: 70%; --rose-scale: 0.62; --flower-delay: 1.4s; }

    .flower .petal {
      animation-delay: calc(var(--delay) + var(--petal-offset, 0s));
    }

    .flower .rose-heart {
      animation-delay: calc(2.45s + var(--petal-offset, 0s)), calc(3s + var(--petal-offset, 0s));
    }

    .leaf {
      z-index: 3;
      width: 245px;
      min-height: 58px;
      padding: 9px 22px;
      color: #f2ffe8;
      background: linear-gradient(145deg, #8cbf80, #50895f 55%, #326b50);
      box-shadow: inset 0 2px 6px rgba(240, 255, 221, 0.3), 0 9px 22px rgba(54, 128, 84, 0.3), 0 0 14px rgba(107, 196, 128, 0.2);
      font-size: 0.83rem;
    }

    .leaf-one { top: 225px; }
    .leaf-two { top: 278px; }
    .leaf-three { top: 331px; }
    .leaf-four { top: 384px; }
    .leaf-five {
      top: 422px;
      right: calc(50% + 13px);
      width: 230px;
      min-height: 48px;
      border-radius: 100% 8% 100% 8%;
      transform-origin: 100% 50%;
      --delay: 3.65s;
      --tilt: 3deg;
    }

    .leaf-one.leaf-left { --delay: 2.45s; --tilt: -7deg; }
    .leaf-two.leaf-right { --delay: 2.7s; --tilt: 7deg; }
    .leaf-three.leaf-left { --delay: 2.95s; --tilt: 7deg; }
    .leaf-four.leaf-right { --delay: 3.2s; --tilt: -7deg; }

    .ground {
      right: 7%;
      bottom: 8px;
      left: 7%;
      border-color: rgba(74, 124, 84, 0.22);
    }

    .bouquet-wrap {
      position: absolute;
      z-index: 5;
      top: 456px;
      left: 50%;
      width: 100px;
      height: 18px;
      border: 1px solid rgba(145, 44, 75, 0.25);
      border-radius: 999px;
      background: linear-gradient(180deg, #ed9aaa, #b83e63);
      box-shadow: 0 4px 10px rgba(109, 38, 63, 0.2), inset 0 2px 3px rgba(255, 227, 231, 0.7);
      opacity: 0;
      transform: translateX(-50%) scale(0.5);
      animation: tie-bow 0.7s 3.8s cubic-bezier(0.2, 0.8, 0.25, 1) forwards;
    }

    .bouquet-wrap::before,
    .bouquet-wrap::after {
      position: absolute;
      top: -5px;
      width: 31px;
      height: 27px;
      border: 2px solid rgba(255, 218, 223, 0.8);
      border-radius: 80% 12% 80% 12%;
      background: linear-gradient(145deg, #ed91a3, #a9365b);
      box-shadow: inset 0 2px 3px rgba(255, 227, 231, 0.48);
      content: "";
    }

    .bouquet-wrap::before { left: 17px; transform: rotate(15deg); }
    .bouquet-wrap::after { right: 17px; transform: rotate(75deg) scaleX(-1); }

    .signoff {
      margin-top: 10px;
      color: #f1bacb;
      font-size: clamp(1rem, 2.5vw, 1.25rem);
    }

    .sparkles {
      position: absolute;
      z-index: 6;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
    }

    .sparkle {
      position: absolute;
      left: var(--x);
      top: var(--y);
      width: var(--size);
      height: var(--size);
      border-radius: 50%;
      background: #ff9fba;
      box-shadow: 0 0 7px 2px rgba(255, 132, 170, 0.85), 0 0 18px 5px rgba(255, 94, 151, 0.55);
      opacity: 0;
      animation: sparkle-rise 2.4s var(--delay) ease-out infinite;
    }

    .sparkle::before,
    .sparkle::after {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 2px;
      height: calc(var(--size) * 3);
      border-radius: 2px;
      background: linear-gradient(transparent, rgba(255, 219, 229, 0.95), transparent);
      content: "";
      transform: translate(-50%, -50%);
    }

    .sparkle::after {
      transform: translate(-50%, -50%) rotate(90deg);
    }

    @keyframes grow-stem {
      to { transform: translateX(-50%) rotate(var(--stem-angle, 0deg)) scaleY(1); }
    }

    @keyframes flower-arrive {
      from { opacity: 0; transform: translate(-50%, 18px) scale(calc(var(--rose-scale, 0.7) * 0.55)); }
      to { opacity: 1; transform: translate(-50%, 0) scale(var(--rose-scale, 0.7)); }
    }

    @keyframes tie-bow {
      to { opacity: 1; transform: translateX(-50%) scale(1); }
    }

    @keyframes glow-arrive {
      from { opacity: 0; scale: 0.65; }
      to { opacity: 1; scale: 1; }
    }

    @keyframes sparkle-rise {
      0% { opacity: 0; transform: translateY(28px) scale(0.35); }
      18% { opacity: 1; }
      75% { opacity: 0.85; }
      100% { opacity: 0; transform: translateY(-58px) scale(1.15); }
    }

    @media (max-width: 620px) {
      .garden { height: 490px; }
      .stem-1 { --stem-angle: -23deg; }
      .stem-2 { --stem-angle: -11deg; }
      .stem-4 { --stem-angle: 11deg; }
      .stem-5 { --stem-angle: 23deg; }
      .rose-1 { left: 30%; top: 48px; --rose-scale: 0.45; }
      .rose-2 { left: 40%; top: 14px; --rose-scale: 0.52; }
      .rose-3 { top: 0; --rose-scale: 0.58; }
      .rose-4 { left: 60%; top: 14px; --rose-scale: 0.52; }
      .rose-5 { left: 70%; top: 48px; --rose-scale: 0.45; }
      .leaf { width: min(43vw, 220px); min-height: 54px; padding: 8px 12px; font-size: 0.73rem; }
      .leaf-left { right: calc(50% + 9px); }
      .leaf-right { left: calc(50% + 9px); }
      .leaf span { max-width: 150px; }
      .leaf-one { top: 221px; }
      .leaf-two { top: 273px; }
      .leaf-three { top: 325px; }
      .leaf-four { top: 377px; }
      .leaf-five { top: 425px; right: calc(50% + 9px); width: min(42vw, 210px); }
      .bouquet-wrap { top: 462px; }
    }

    @media (max-width: 360px) {
      .garden { height: 480px; }
      .leaf { width: 42vw; font-size: 0.68rem; }
      .leaf span { max-width: 125px; }
      .leaf-five { width: 42vw; }
      .leaf-one { top: 218px; }
      .leaf-two { top: 268px; }
      .leaf-three { top: 318px; }
      .leaf-four { top: 368px; }
      .leaf-five { top: 418px; }
      .bouquet-wrap { top: 455px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-delay: 0ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>
  <main class="card">
    <p class="eyebrow">Un detalle hecho con cariño</p>
    <h1>¡Feliz cumpleaños, <span class="birthday-name">Daniela Catimay</span>!</h1>
    <p class="intro">Que este nuevo año de vida florezca lleno de alegría, sueños cumplidos y momentos inolvidables.</p>

    <section class="garden" aria-label="Ramo de cinco rosas animadas con frases motivadoras en sus hojas">
      <div class="glow" aria-hidden="true"></div>
      <div class="sparkles" aria-hidden="true">
        <i class="sparkle" style="--x: 25%; --y: 30%; --size: 5px; --delay: 1.8s"></i>
        <i class="sparkle" style="--x: 35%; --y: 18%; --size: 4px; --delay: 2.2s"></i>
        <i class="sparkle" style="--x: 45%; --y: 24%; --size: 6px; --delay: 2.6s"></i>
        <i class="sparkle" style="--x: 56%; --y: 14%; --size: 4px; --delay: 2s"></i>
        <i class="sparkle" style="--x: 67%; --y: 28%; --size: 5px; --delay: 2.8s"></i>
        <i class="sparkle" style="--x: 76%; --y: 38%; --size: 4px; --delay: 2.4s"></i>
        <i class="sparkle" style="--x: 30%; --y: 44%; --size: 3px; --delay: 3s"></i>
        <i class="sparkle" style="--x: 70%; --y: 50%; --size: 5px; --delay: 3.2s"></i>
      </div>
      <div class="stem stem-1" aria-hidden="true"></div>
      <div class="stem stem-2" aria-hidden="true"></div>
      <div class="stem stem-3" aria-hidden="true"></div>
      <div class="stem stem-4" aria-hidden="true"></div>
      <div class="stem stem-5" aria-hidden="true"></div>
      <div class="flower rose rose-1" aria-hidden="true">
        <span class="petal" style="--angle: 0deg; --delay: 1.45s"></span>
        <span class="petal" style="--angle: 45deg; --delay: 1.55s"></span>
        <span class="petal" style="--angle: 90deg; --delay: 1.65s"></span>
        <span class="petal" style="--angle: 135deg; --delay: 1.75s"></span>
        <span class="petal" style="--angle: 180deg; --delay: 1.85s"></span>
        <span class="petal" style="--angle: 225deg; --delay: 1.95s"></span>
        <span class="petal" style="--angle: 270deg; --delay: 2.05s"></span>
        <span class="petal" style="--angle: 315deg; --delay: 2.15s"></span>
        <span class="petal petal-inner" style="--angle: 22deg; --delay: 2.05s"></span>
        <span class="petal petal-inner" style="--angle: 82deg; --delay: 2.15s"></span>
        <span class="petal petal-inner" style="--angle: 142deg; --delay: 2.25s"></span>
        <span class="petal petal-inner" style="--angle: 202deg; --delay: 2.35s"></span>
        <span class="petal petal-inner" style="--angle: 262deg; --delay: 2.45s"></span>
        <span class="petal petal-inner" style="--angle: 322deg; --delay: 2.55s"></span>
        <span class="petal petal-center" style="--angle: 0deg; --delay: 2.35s"></span>
        <span class="rose-heart"></span>
      </div>

      <div class="leaf leaf-left leaf-one"><span>Confía en todo lo que puedes lograr</span></div>
      <div class="leaf leaf-right leaf-two"><span>Cada día es una nueva oportunidad</span></div>
      <div class="leaf leaf-left leaf-three"><span>Tus sueños merecen crecer</span></div>
      <div class="leaf leaf-right leaf-four"><span>Nunca dejes de creer en ti</span></div>
      <div class="leaf leaf-five"><span>Lo mejor de tu historia aún florece</span></div>
      <div class="bouquet-wrap" aria-hidden="true"></div>
      <div class="ground" aria-hidden="true"></div>
    </section>

    <p class="signoff">Que la vida te regale tantas sonrisas como flores tiene este ramo.</p>
    <button class="replay" type="button" id="replay">Ver florecer otra vez</button>
  </main>

  <script>
    const replayButton = document.getElementById('replay');
    const firstRose = document.querySelector('.rose-1');
    for (let roseNumber = 2; roseNumber <= 5; roseNumber += 1) {
      const rose = firstRose.cloneNode(true);
      rose.className = `flower rose rose-${roseNumber}`;
      rose.style.setProperty('--petal-offset', `${(roseNumber - 1) * 0.2}s`);
      for (const petal of rose.querySelectorAll('.petal')) {
        const delay = Number.parseFloat(petal.style.getPropertyValue('--delay'));
        petal.style.setProperty('--delay', `${delay + (roseNumber - 1) * 0.2}s`);
      }
      document.querySelector('.garden').append(rose);
    }

    const replayElements = document.querySelectorAll(
      '.glow, .sparkle, .stem, .flower, .petal, .rose-heart, .leaf, .bouquet-wrap'
    );

    replayButton.addEventListener('click', () => {
      for (const element of replayElements) {
        element.style.animation = 'none';
      }
      void document.body.offsetWidth;
      for (const element of replayElements) {
        element.style.animation = '';
      }
    });
  </script>
</body>
</html>


  

