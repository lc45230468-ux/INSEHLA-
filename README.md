# INSEHLA-
Tailwind - Backend: Supabase - Base de datos PostgreSQL - Realtime/WebSockets - PWA responsive - Compatible Android 8+, iPhone y PC  ---  1. LOGIN Y USUARIOS  ---  Implementar:  - Login real con:   - Código + contraseña   - Google   -  - documentos - Agregar:   - fecha de nal
insehla-app/
├── index.html
├── manifest.json
├── sw.js
├── css/
│   └── style.css
├── js/
│   └── app.js
└── assets/
    └── icons/
        ├── icon-192x192.png
        └── icon-51<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#1a1a2e">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>INSEHLA - Certificaciones Industriales</title>
    <link rel="manifest" href="manifest.json">
    <link rel="apple-touch-icon" href="assets/icons/icon-192x192.png">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="css/style.css">
    <style>
        /* Estilos generales */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #0a0f1a; color: #e0e0e0; overflow-x: hidden; }
        .hidden { display: none !important; }
        .screen { width: 100%; min-height: 100vh; }
        
        /* Splash Screen */
        #splashScreen {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(135deg, #0d1b2a, #0a0f1a);
            display: flex; align-items: center; justify-content: center; z-index: 9999;
            animation: fadeOut 2s ease 2s forwards;
        }
        .splash-content { text-align: center; }
        .splash-logo { width: 100px; height: 100px; animation: pulse 1.5s infinite; }
        .splash-title { color: #e63946; font-size: 2.5rem; font-weight: 800; letter-spacing: 2px; }
        .splash-subtitle { color: #8892a0; font-size: 1rem; }
        .loader { width: 50px; height: 50px; border: 5px solid #1b2838; border-top: 5px solid #e63946; border-radius: 50%; animation: spin 1s linear infinite; margin: 20px auto; }
        
        @keyframes spin { to { transform: rotate(360deg); } }
        @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.05); } }
        @keyframes fadeOut { to { opacity: 0; visibility: hidden; } }
        
        /* Login */
        #loginScreen { background: linear-gradient(135deg, #0d1b2a, #0a0f1a); display: flex; align-items: center; justify-content: center; min-height: 100vh; padding: 20px; }
        .login-container { max-width: 400px; width: 100%; }
        .login-header { text-align: center; margin-bottom: 30px; }
        .login-header img { width: 80px; }
        .login-header h2 { color: #e63946; font-size: 2rem; }2x512.png
