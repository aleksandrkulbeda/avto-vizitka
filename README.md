<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#FFF9F2" />
  <title>AVTO AKSESSUAR — Цифровая визитка</title>
  <meta name="description" content="Запчасти: ходовая, мотор, кузов • Масла и автохимия" />
  <meta property="og:title" content="AVTO AKSESSUAR — Цифровая визитка" />
  <meta property="og:description" content="Запчасти: ходовая, мотор, кузов • Масла и автохимия" />
  <meta property="og:type" content="website" />
  <style>
    :root {
      --bg: #FFF9F2;
      --orange-start: #FB923C;
      --orange-end: #EA580C;
      --purple-start: #8B5CF6;
      --purple-end: #6D28D9;
      --whatsapp-start: #22C55E;
      --whatsapp-end: #16A34A;
      --radius: 16px;
      --ease: cubic-bezier(0.16, 1, 0.3, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html {
      background-color: var(--bg);
      color: #1E1B4B;
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, system-ui, sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      text-size-adjust: 100%;
    }

    body {
      position: relative;
      margin: 0;
      min-height: 100dvh;
      background-color: transparent;
      
      color: #1E1B4B;
      line-height: 1.45;
      display: flex;
      justify-content: center;
      padding: max(42px, env(safe-area-inset-top)) 16px max(48px, env(safe-area-inset-bottom));
    }

    .bg-photo {
      position: fixed;
      inset: 0;
      z-index: 0;
      background-image: url("data:image/webp;base64,UklGRmrWAABXRUJQ
