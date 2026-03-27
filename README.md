<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LEVEL UP | Business Ads</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --dark-bg: #0a0a0a;
            --card-bg: #161616;
            --text: #ffffff;
            --accent: #bc9b2f;
            --error: #ff4d4d;
            --whatsapp: #25d366;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        body { background-color: var(--dark-bg); color: var(--text); overflow-x: hidden; }

        .screen { display: none; min-height: 100vh; padding: 20px; }
        .active { display: flex; flex-direction: column; }
        
        .btn-gold { 
            background: var(--gold); color: #000; padding: 12px; border-radius: 10px; 
            border: none; font-weight: 700; cursor: pointer; width: 100%; transition: 0.3s;
        }
        .btn-gold:hover { background: var(--accent); transform: translateY(-2px); }

        /* --- Registro / Inicio --- */
        #welcome-screen { align-items: center; justify-content: center; text-align: center; }
        .logo-box h1 { font-size: 3.5rem; color: var(--gold); letter-spacing: 4px; }
        .form-card { background: var(--card-bg); padding: 30px; border-radius: 20px; width: 100%; max-width: 400px; margin-top: 20px; border: 1px solid #222; }
        input { width: 100%; padding: 12px; margin: 10px 0; background: #222; border: 1px solid #333; color: white; border-radius: 8px; }

        /* --- Dashboard --- */
        .header { background: var(--card-bg); padding: 20px; border-radius: 15px; margin-bottom: 20px; border-bottom: 2px solid var(--gold); }
        .balance-area { display: flex; justify-content: space-between; align-items: center; }
        .grid-actions { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin-top: 20px; }
        .action-card { background: var(--card-bg); padding: 25px; border-radius: 15px; text-align: center; cursor: pointer; border: 1px solid #222; transition: 0.3s; }
        .action-card:hover { border-color: var(--gold); background: #1a1a1a; }

        /* --- Modales --- */
        .modal { 
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; 
            background: rgba(0,0,0,0.9); z-index: 1000; justify-content: center; align-items: center; 
        }
        .modal-content { background: var(--card-bg); width: 90%; max-width: 450px; padding: 30px; border-radius: 20px; position: relative; border: 1px solid var(--gold); }
        .close-modal { position: absolute; top: 15px; right: 20px; font-size: 24px; cursor: pointer; color: var(--gold); }

        /* --- Perfil --- */
        .profile-img-container { text-align: center; margin-bottom: 20px; }
        .profile-pic { width: 100px; height: 100px; border-radius: 50%; border: 2px solid var(--gold); object-fit: cover; }
        .info-item { background: #222; padding: 10px; border-radius: 8px; margin-bottom: 10px; font-size: 0.9rem; }

        .method-opt { 
            display: flex; align-items: center; background: #222; padding: 15px; 
            margin: 10px 0; border-radius: 10px; cursor: pointer; border: 1px solid transparent;
        }
    </style>
</head>
<body>

    <section id="welcome-screen" class="screen active">
        <div class="logo-box">
            <h1>LEVEL UP</h1>
            <p style="letter-spacing: 3px; font-weight: 300;">MARKETING SOLUTIONS</p>
        </div>
        <div class="form-card">
            <h2>Crear Cuenta</h2>
            <input type="text" id="reg-name" placeholder="Nombre Completo">
            <input type="number" id="reg-phone" placeholder="Número de Celular">
            <input type="password" id="reg-pass" placeholder="Contraseña">
            <button class="btn-gold" onclick="doLogin()">REGISTRARSE E INGRESAR</button>
        </div>
    </section>

    <section id="dashboard" class="screen">
        <div class="header">
            <div class="balance-area">
                <div>
                    <p style="font-size: 0.8rem; opacity: 0.7;">Saldo Disponible</p>
                    <h2 id="balance-val">S/ ****</h2>
                </div>
                <button onclick="toggleViewBalance()" style="background:none; border:none; color:white; font-size:1.5rem; cursor:pointer;">👁️</button>
            </div>
            <div style="display: flex; gap: 10px; margin-top: 15px;">
                <button class="btn-gold" onclick="openModal('modal-deposito')">DEPOSITAR</button>
                <button class="btn-gold" style="background:#fff" onclick="openModal('modal-retiro')">RETIRAR</button>
            </div>
        </div>

        <div class="grid-actions">
            <div class="action-card" onclick="openModal('modal-capacitacion')">
                <p style="font-size:2rem;">🎓</p>
                <p>Capacitación</p>
            </div>
            <div class="action-card" onclick="openModal('modal-perfil')">
                <p style="font-size:2rem;">👤</p>
                <p>Mi Perfil</p>
            </div>
            
            <div class="action-card" onclick="goToWhatsapp()" style="border-color: var(--whatsapp);">
                <p style="font-size:2rem;">🟢</p>
                <p>Soporte</p>
            </div>

            <div class="action-card" onclick="alert('Sección de Contacto')">
                <p style="font-size:2rem;">📞</p>
                <p>Contacto</p>
            </div>
        </div>

        <button onclick="logout()" style="margin-top: 40px; background:none; border:none; color:var(--error); width:100%; cursor:pointer; font-weight:bold;">CERRAR SESIÓN</button>
    </section>

    <div id="modal-deposito" class="modal"><div class="modal-content"><span class="close-modal" onclick="closeModal('modal-deposito')">&times;</span><h3>Depositar</h3><div class="method-opt">Yape</div><div class="method-opt">Plin</div><div class="method-opt">Transferencia</div></div></div>
    
    <div id="modal-retiro" class="modal"><div class="modal-content"><span class="close-modal" onclick="closeModal('modal-retiro')">&times;</span><h3>Retirar Fondos</h3><div class="method-opt" onclick="alert('Plin Seleccionado')">🔵 Plin</div><input type="number" placeholder="Monto S/"><button class="btn-gold">Retirar</button></div></div>

    <div id="modal-capacitacion" class="modal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeModal('modal-capacitacion')">&times;</span>
            <h3>Capacitación</h3>
            <div class="info-item"><a href="https://www.google.com" target="_blank" style="color:var(--gold)">Link de Capacitación 1</a></div>
            <div class="info-item"><a href="https://www.youtube.com" target="_blank" style="color:var(--gold)">Link de Capacitación 2</a></div>
        </div>
    </div>

    <div id="modal-perfil" class="modal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeModal('modal-perfil')">&times;</span>
            <div class="profile-img-container"><img src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png" id="user-photo" class="profile-pic"><br><input type="file" id="file-input" style="display:none" onchange="updatePhoto(event)"><label for="file-input" style="font-size:0.7rem; color:var(--gold); cursor:pointer;">Cambiar Foto</label></div>
            <h4>Editar Información</h4>
            <input type="text" id="edit-name" placeholder="Nombre">
            <input type="number" id="edit-phone" placeholder="Número">
            <input type="password" placeholder="Nueva Contraseña">
            <button class="btn-gold" onclick="alert('Guardado')">GUARDAR</button>
        </div>
    </div>

    <script>
        function doLogin() {
            if(document.getElementById('reg-name').value === "") return alert("Ingresa tu nombre");
            document.getElementById('welcome-screen').classList.remove('active');
            document.getElementById('dashboard').classList.add('active');
        }

        function logout() { location.reload(); }

        let isHidden = true;
        function toggleViewBalance() {
            document.getElementById('balance-val').innerText = isHidden ? "S/ 2,450.00" : "S/ ****";
            isHidden = !isHidden;
        }

        function openModal(id) { document.getElementById(id).style.display = 'flex'; }
        function closeModal(id) { document.getElementById(id).style.display = 'none'; }

        // FUNCIÓN DE WHATSAPP
        function goToWhatsapp() {
            const numero = "51922057027"; // Código de Perú (51) + número
            const mensaje = encodeURIComponent("Hola LEVEL UP, necesito soporte técnico.");
            window.open(`https://wa.me/${numero}?text=${mensaje}`, '_blank');
        }

        function updatePhoto(event) {
            const reader = new FileReader();
            reader.onload = function() { document.getElementById('user-photo').src = reader.result; }
            reader.readAsDataURL(event.target.files[0]);
        }
    </script>
</body>
</html>

