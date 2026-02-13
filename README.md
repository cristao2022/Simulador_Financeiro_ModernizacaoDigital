# Simulador_Financeiro_ModernizacaoDigital
Simulador Financeiro do Projeto Modernizacao Digital em Angola
<!DOCTYPE html>
<html lang="pt-AO">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Simulador TCO PulsarTech - Compare custos PC Tradicional vs Thin Client e descubra economias de até 80%">
    <title>PulsarTech · Simulador Estratégico TCO · PC vs Thin Client</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');

        :root {
            --primary: #0A2647;
            --secondary: #1E3A5F;
            --accent: #00C2CB;
            --accent-light: #E6F7F8;
            --success: #00A36C;
            --success-light: #E0F5E9;
            --warning: #FF8A5C;
            --warning-light: #FFF1E8;
            --danger: #D64B4B;
            --danger-light: #FDE7E7;
            --gray-50: #F9FAFB;
            --gray-100: #F3F4F6;
            --gray-200: #E5E7EB;
            --gray-300: #D1D5DB;
            --gray-600: #4B5563;
            --gray-800: #1F2937;
            --gradient-1: linear-gradient(135deg, #0A2647 0%, #1E3A5F 100%);
            --gradient-2: linear-gradient(135deg, #00C2CB 0%, #00A0A8 100%);
            --gradient-3: linear-gradient(135deg, #FF8A5C 0%, #FF6B3D 100%);
            --gradient-4: linear-gradient(135deg, #00A36C 0%, #008B5A 100%);
            --shadow-sm: 0 2px 4px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
            --shadow-lg: 0 10px 25px rgba(0,0,0,0.1);
            --shadow-xl: 0 20px 40px rgba(0,0,0,0.15);
            --shadow-inner: inset 0 2px 4px rgba(0,0,0,0.05);
            --border-radius-sm: 12px;
            --border-radius-md: 16px;
            --border-radius-lg: 24px;
            --border-radius-xl: 32px;
        }

        body {
            background: linear-gradient(145deg, #F0F5FA 0%, #E4ECF5 100%);
            padding: 30px;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url('data:image/svg+xml,<svg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg"><path d="M30 0L60 30L30 60L0 30L30 0Z" fill="rgba(0,194,203,0.02)"/></svg>');
            background-size: 60px 60px;
            pointer-events: none;
            z-index: 0;
        }

        .simulator-wrapper {
            max-width: 1600px;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: var(--border-radius-xl);
            box-shadow: var(--shadow-xl);
            padding: 40px 45px;
            border: 1px solid rgba(255,255,255,0.5);
            position: relative;
            z-index: 1;
        }

        .header-pulsar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid rgba(0,194,203,0.2);
            background: white;
            padding: 20px 30px;
            border-radius: var(--border-radius-lg);
            box-shadow: var(--shadow-sm);
        }

        .logo-box {
            background: var(--gradient-1);
            padding: 15px 25px;
            border-radius: var(--border-radius-md);
            color: white;
            font-weight: 700;
            font-size: 24px;
            letter-spacing: 2px;
            border: 1px solid rgba(255,255,255,0.1);
            box-shadow: var(--shadow-lg);
            display: flex;
            flex-direction: column;
            align-items: center;
            line-height: 1.2;
            position: relative;
            overflow: hidden;
        }

        .logo-box::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.1) 50%, transparent 70%);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }

        .logo-box span:first-child {
            font-size: 28px;
            color: white;
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .logo-box span:last-child {
            font-size: 16px;
            letter-spacing: 4px;
            color: var(--accent);
            font-weight: 400;
        }

        .badge-parceiro {
            background: var(--accent-light);
            color: var(--secondary);
            padding: 10px 20px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 14px;
            border: 1px solid var(--accent);
            box-shadow: var(--shadow-sm);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .badge-parceiro::before {
            content: '⚡';
            font-size: 18px;
        }

        .hero-title {
            text-align: center;
            margin: 30px 0 35px;
            padding: 35px 40px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: var(--border-radius-xl);
            box-shadow: var(--shadow-xl);
            border: 1px solid rgba(255,255,255,0.2);
            position: relative;
            overflow: hidden;
        }

        .hero-title::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.2) 0%, transparent 70%);
            animation: pulse-bg 4s ease-in-out infinite;
        }

        @keyframes pulse-bg {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.2); opacity: 0.8; }
        }

        .hero-title h2 {
            font-size: 56px;
            font-weight: 800;
            color: white;
            text-shadow: 0 4px 8px rgba(0,0,0,0.2);
            letter-spacing: 2px;
            margin-bottom: 15px;
            position: relative;
            z-index: 2;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        .hero-title .subhero {
            font-size: 26px;
            font-weight: 600;
            color: rgba(255,255,255,0.95);
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
            background: rgba(0,0,0,0.2);
            display: inline-block;
            padding: 12px 30px;
            border-radius: 50px;
            border: 1px solid rgba(255,255,255,0.3);
            backdrop-filter: blur(5px);
            position: relative;
            z-index: 2;
        }

        .badge-pulsar {
            background: var(--gradient-2);
            color: white;
            padding: 10px 22px;
            border-radius: 40px;
            font-size: 15px;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 25px;
            letter-spacing: 1px;
            box-shadow: var(--shadow-md);
            border: 1px solid rgba(255,255,255,0.3);
        }

        .dual-column {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
            margin-bottom: 35px;
        }

        .param-card {
            background: white;
            border-radius: var(--border-radius-lg);
            padding: 28px;
            border: 1px solid rgba(0,194,203,0.1);
            box-shadow: var(--shadow-md);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .param-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--gradient-2);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .param-card:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .param-card:hover::before {
            opacity: 1;
        }

        .param-card.pc::before {
            background: linear-gradient(90deg, var(--danger), var(--warning));
        }

        .param-card.tc::before {
            background: linear-gradient(90deg, var(--accent), var(--success));
        }

        .param-card h3 {
            font-size: 22px;
            font-weight: 700;
            padding-bottom: 15px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 2px solid;
        }

        .param-card.pc h3 {
            color: var(--danger);
            border-bottom-color: var(--danger-light);
        }

        .param-card.tc h3 {
            color: var(--accent);
            border-bottom-color: var(--accent-light);
        }

        .input-group {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            align-items: center;
            padding: 8px 12px;
            background: var(--gray-50);
            border-radius: var(--border-radius-sm);
            transition: all 0.2s ease;
        }

        .input-group:hover {
            background: white;
            box-shadow: var(--shadow-sm);
        }

        .input-group label {
            font-weight: 500;
            color: var(--gray-600);
            font-size: 14px;
            flex: 1;
        }

        .input-group input {
            width: 120px;
            padding: 10px 12px;
            border: 2px solid var(--gray-200);
            border-radius: var(--border-radius-sm);
            font-size: 14px;
            font-weight: 600;
            color: var(--gray-800);
            background: white;
            text-align: right;
            transition: all 0.2s ease;
        }

        .input-group input:focus {
            border-color: var(--accent);
            outline: none;
            box-shadow: 0 0 0 3px rgba(0,194,203,0.1);
        }

        .resumo-invest {
            background: linear-gradient(135deg, var(--gray-50), white);
            padding: 18px 20px;
            border-radius: var(--border-radius-md);
            margin-top: 20px;
            font-weight: 700;
            text-align: center;
            font-size: 16px;
            border: 1px solid var(--gray-200);
            box-shadow: var(--shadow-inner);
        }

        .pc .resumo-invest {
            color: var(--danger);
            background: var(--danger-light);
            border-color: var(--danger);
        }

        .tc .resumo-invest {
            color: var(--accent);
            background: var(--accent-light);
            border-color: var(--accent);
        }

        .btn {
            background: var(--gradient-2);
            color: white;
            padding: 16px 40px;
            border: none;
            border-radius: 50px;
            font-size: 18px;
            font-weight: 700;
            cursor: pointer;
            box-shadow: var(--shadow-lg);
            border: 1px solid rgba(255,255,255,0.3);
            letter-spacing: 1px;
            display: block;
            width: 100%;
            max-width: 500px;
            margin: 30px auto;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .btn::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.3) 50%, transparent 70%);
            transform: translateX(-100%) translateY(-100%) rotate(45deg);
            transition: transform 0.6s ease;
        }

        .btn:hover::after {
            transform: translateX(100%) translateY(100%) rotate(45deg);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-xl);
        }

        .btn:active {
            transform: translateY(0);
        }

        .highlight-box {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 30px;
            border-radius: var(--border-radius-lg);
            margin: 30px 0;
            text-align: center;
            box-shadow: var(--shadow-lg);
            position: relative;
            overflow: hidden;
        }

        .highlight-box h3 {
            font-size: 28px;
            margin-bottom: 15px;
            font-weight: 700;
        }

        .highlight-box p {
            font-size: 42px;
            font-weight: 800;
            letter-spacing: 2px;
        }

        .destaque {
            background: white;
            border-radius: var(--border-radius-lg);
            padding: 30px 35px;
            margin: 30px 0;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
            box-shadow: var(--shadow-md);
            border: 1px solid var(--gray-200);
        }

        .destaque-item {
            text-align: center;
            flex: 1;
            min-width: 150px;
        }

        .destaque-label {
            font-size: 16px;
            color: var(--gray-600);
            margin-bottom: 8px;
            font-weight: 500;
        }

        .destaque-value {
            font-size: 28px;
            font-weight: 800;
        }

        .destaque-value.pc {
            color: var(--danger);
        }

        .destaque-value.tc {
            color: var(--accent);
        }

        .destaque-value.success {
            color: var(--success);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 25px 0;
            font-size: 15px;
            border-radius: var(--border-radius-lg);
            overflow: hidden;
            box-shadow: var(--shadow-lg);
            background: white;
        }

        th {
            background: var(--gradient-1);
            color: white;
            font-weight: 600;
            padding: 18px 15px;
            font-size: 15px;
            letter-spacing: 0.5px;
        }

        td {
            padding: 15px 15px;
            border-bottom: 1px solid var(--gray-200);
        }

        tr:last-child td {
            border-bottom: none;
        }

        .valor {
            font-weight: 700;
            color: var(--gray-800);
        }

        .poupanca {
            background-color: var(--success-light);
            font-weight: 700;
            color: var(--success);
        }

        .roi-highlight {
            background: var(--gradient-1);
            color: white;
            padding: 35px 40px;
            border-radius: var(--border-radius-lg);
            margin: 30px 0;
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 30px;
            box-shadow: var(--shadow-xl);
            position: relative;
            overflow: hidden;
        }

        .roi-highlight::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: rotate 10s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .roi-item {
            text-align: center;
            min-width: 200px;
            position: relative;
            z-index: 2;
        }

        .roi-label {
            font-size: 20px;
            font-weight: 500;
            opacity: 0.9;
            display: block;
            margin-bottom: 10px;
        }

        .roi-value {
            font-size: 56px;
            font-weight: 800;
            display: block;
            line-height: 1;
            text-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }

        .payback-graph {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
            margin-top: 25px;
        }

        .graph-item {
            background: white;
            padding: 20px 15px;
            border-radius: var(--border-radius-lg);
            text-align: center;
            font-weight: 600;
            box-shadow: var(--shadow-md);
            transition: all 0.3s ease;
            border: 1px solid var(--gray-200);
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .graph-item:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .graph-year {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 8px;
            color: var(--gray-800);
        }

        .graph-value {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .graph-status {
            font-size: 12px;
            font-weight: 600;
            padding: 4px 8px;
            border-radius: 20px;
            display: inline-block;
            margin-top: 5px;
        }

        .graph-status.positive {
            background: var(--success-light);
            color: var(--success);
        }

        .graph-status.negative {
            background: var(--danger-light);
            color: var(--danger);
        }

        .notas {
            background: white;
            padding: 25px 30px;
            border-radius: var(--border-radius-lg);
            margin-top: 35px;
            font-size: 14px;
            color: var(--gray-600);
            border-left: 5px solid var(--accent);
            line-height: 1.8;
            box-shadow: var(--shadow-md);
        }

        .footer {
            margin-top: 50px;
            text-align: center;
            color: var(--gray-600);
            font-size: 14px;
            border-top: 2px dashed var(--gray-300);
            padding-top: 30px;
        }

        .footer-brand {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-bottom: 15px;
            font-size: 18px;
        }

        .footer-brand .pulsar {
            font-weight: 800;
            color: var(--primary);
        }

        .footer-brand .systems {
            color: var(--accent);
            font-weight: 600;
        }

        .tooltip {
            position: relative;
            display: inline-block;
            cursor: help;
        }

        .tooltip .tooltip-text {
            visibility: hidden;
            width: 200px;
            background-color: var(--gray-800);
            color: white;
            text-align: center;
            padding: 8px 12px;
            border-radius: var(--border-radius-sm);
            position: absolute;
            z-index: 10;
            bottom: 125%;
            left: 50%;
            transform: translateX(-50%);
            opacity: 0;
            transition: opacity 0.3s;
            font-size: 12px;
            pointer-events: none;
        }

        .tooltip:hover .tooltip-text {
            visibility: visible;
            opacity: 1;
        }

        @media (max-width: 768px) {
            body {
                padding: 15px;
            }

            .simulator-wrapper {
                padding: 20px;
            }

            .header-pulsar {
                flex-direction: column;
                text-align: center;
                gap: 15px;
            }

            .hero-title h2 {
                font-size: 36px;
            }

            .hero-title .subhero {
                font-size: 18px;
            }

            .dual-column {
                grid-template-columns: 1fr;
            }

            .destaque {
                flex-direction: column;
                text-align: center;
            }

            .roi-highlight {
                flex-direction: column;
            }

            .btn {
                width: 100%;
            }

            .payback-graph {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="simulator-wrapper">
        <!-- HEADER -->
        <div class="header-pulsar">
            <div class="logo-box">
                <span>PULSAR TECH</span>
                <span>SYSTEMS AND TECHNOLOGIES</span>
            </div>
            <div class="badge-parceiro">
                Parceiro Estratégico de Modernização Digital de Angola
            </div>
            <div style="text-align: right; color: var(--gray-600);">
                <strong>Luanda, 2026</strong><br>
                <span style="font-size: 13px;">Simulador Estratégico v2.0</span>
            </div>
        </div>

        <!-- TÍTULO ANIMADO -->
        <div class="hero-title">
            <h2>⚡ PARE DE QUEIMAR DINHEIRO! ⚡</h2>
            <div class="subhero">PC Tradicional vs Thin Client PulsarTech · Poupe até 80%</div>
        </div>

        <div class="badge-pulsar">
            📊 CUSTOS ANUAIS SEPARADOS · PC ESQUERDA · TC DIREITA
        </div>

        <!-- COLUNAS GÉMEAS -->
        <div class="dual-column">
            <!-- PC TRADICIONAL -->
            <div class="param-card pc">
                <h3>
                    <span style="font-size: 28px;">🖥️</span>
                    PC TRADICIONAL
                </h3>
                
                <div style="background: var(--danger-light); padding: 15px; border-radius: var(--border-radius-md); margin-bottom: 25px; border: 2px solid var(--danger);">
                    <div style="display: flex; justify-content: space-between; font-weight: 700; align-items: center;">
                        <span style="color: var(--danger);">Utilizadores</span>
                        <input type="number" id="numUsers" value="50" min="1" max="10000" step="1" 
                               style="width: 100px; background: white; border: 2px solid var(--danger); border-radius: var(--border-radius-sm); padding: 10px; text-align: center; font-weight: 700;">
                    </div>
                </div>
                
                <div style="font-weight: 700; color: var(--danger); margin-bottom: 15px; display: flex; align-items: center; gap: 8px;">
                    <span>💰</span> CUSTOS DE AQUISIÇÃO (INICIAL)
                </div>
                
                <div class="input-group">
                    <label>Custo unitário PC</label>
                    <input type="number" id="custoPC" value="500" min="0" step="10">
                </div>
                <div class="input-group">
                    <label>Monitor</label>
                    <input type="number" id="monitorPC" value="105" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Teclado + Rato</label>
                    <input type="number" id="kbmPC" value="25" min="0" step="5">
                </div>
                <div class="input-group">
                    <label style="color: var(--danger); font-weight: 600;">🔄 Rede (switch, router, cabo)</label>
                    <input type="number" id="redePC" value="2750" min="0" step="50">
                </div>
                
                <div class="resumo-invest">
                    💵 Investimento inicial PC: <span id="custoTotalPCDisplay">28.250</span> USD
                </div>
                
                <div style="font-weight: 700; color: var(--danger); margin: 25px 0 15px; display: flex; align-items: center; gap: 8px;">
                    <span>📆</span> CUSTOS ANUAIS (POR UTILIZADOR)
                </div>
                
                <div class="input-group">
                    <label>Licenças (ano)</label>
                    <input type="number" id="licPC" value="120" min="0" step="10">
                </div>
                <div class="input-group">
                    <label>Manutenção (ano)</label>
                    <input type="number" id="manutPC" value="150" min="0" step="10">
                </div>
                <div class="input-group">
                    <label>Energia (ano)</label>
                    <input type="number" id="energPC" value="90" min="0" step="5">
                </div>
                
                <div style="font-weight: 700; color: var(--danger); margin: 25px 0 15px; display: flex; align-items: center; gap: 8px;">
                    <span>🔄</span> SUBSTITUIÇÃO (2º CICLO)
                </div>
                <div class="input-group">
                    <label>PC novo (ano 3)</label>
                    <input type="number" id="substPC" value="500" min="0" step="10">
                </div>
                
                <div class="resumo-invest" style="margin-top: 25px;">
                    📊 Custo anual operacional (total): <span id="custoAnualPCTotal">18.000</span> USD/ano
                </div>
            </div>
            
            <!-- THIN CLIENT PULSARTECH -->
            <div class="param-card tc">
                <h3>
                    <span style="font-size: 28px;">⚡</span>
                    THIN CLIENT PULSARTECH
                </h3>
                
                <div style="font-weight: 700; color: var(--accent); margin-bottom: 15px; display: flex; align-items: center; gap: 8px;">
                    <span>💰</span> CUSTOS DE AQUISIÇÃO (INICIAL)
                </div>
                
                <div class="input-group">
                    <label>Thin Client unitário</label>
                    <input type="number" id="custoTC" value="125" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Monitor</label>
                    <input type="number" id="monitorTC" value="105" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Teclado + Rato</label>
                    <input type="number" id="kbmTC" value="25" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Servidor central</label>
                    <input type="number" id="servidor" value="3400" min="0" step="100">
                </div>
                <div class="input-group">
                    <label style="color: var(--accent); font-weight: 600;">🔄 Rede (switch, router, cabo)</label>
                    <input type="number" id="redeTC" value="2750" min="0" step="50">
                </div>
                
                <div class="resumo-invest">
                    💵 Investimento inicial TC: <span id="custoInfraTC">13.650</span> USD
                </div>
                
                <div style="font-weight: 700; color: var(--accent); margin: 25px 0 15px; display: flex; align-items: center; gap: 8px;">
                    <span>📆</span> CUSTOS ANUAIS (POR UTILIZADOR)
                </div>
                
                <div class="input-group">
                    <label>Licenças (ano)</label>
                    <input type="number" id="licTC" value="30" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Manutenção (ano)</label>
                    <input type="number" id="manutTC" value="25" min="0" step="5">
                </div>
                <div class="input-group">
                    <label>Energia (ano)</label>
                    <input type="number" id="energTC" value="5" min="0" step="1">
                </div>
                
                <div style="font-weight: 700; color: var(--accent); margin: 25px 0 15px; display: flex; align-items: center; gap: 8px;">
                    <span>🔄</span> SUBSTITUIÇÃO (2º CICLO)
                </div>
                <div class="input-group">
                    <label>Thin Client (ano 3)</label>
                    <input type="number" id="substTC" value="0" min="0" step="1" readonly style="background: var(--accent-light);">
                </div>
                
                <div class="resumo-invest" style="margin-top: 25px;">
                    📊 Custo anual operacional (total): <span id="custoAnualTCTotal">3.000</span> USD/ano
                </div>
            </div>
        </div>

        <!-- BOTÃO CALCULAR -->
        <button class="btn" id="calcularBtn">
            📈 CALCULAR TCO / ROI / PAYBACK
        </button>

        <!-- ECONOMIA DESTAQUE -->
        <div class="highlight-box">
            <h3>💰 Economia Potencial</h3>
            <p><span id="economiaPercentual">83.0</span>% de redução de custos em 5 anos</p>
        </div>

        <!-- RESULTADOS TCO -->
        <div class="destaque">
            <div class="destaque-item">
                <div class="destaque-label">TCO 5 ANOS (PC)</div>
                <div class="destaque-value pc"><span id="tcoPC_5y">97.250</span> USD</div>
            </div>
            <div class="destaque-item">
                <div class="destaque-label">TCO 5 ANOS (TC)</div>
                <div class="destaque-value tc"><span id="tcoTC_5y">28.650</span> USD</div>
            </div>
            <div class="destaque-item">
                <div class="destaque-label">Poupança Total</div>
                <div class="destaque-value success"><span id="poupancaAbsoluta">68.600</span> USD</div>
            </div>
        </div>

        <!-- ROI E PAYBACK -->
        <div class="roi-highlight">
            <div class="roi-item">
                <span class="roi-label">📊 ROI 5 ANOS</span>
                <span class="roi-value" id="roiPercent">311</span>
                <span style="font-size: 24px;">%</span>
            </div>
            <div class="roi-item">
                <span class="roi-label">⏱️ PAYBACK</span>
                <span class="roi-value" id="paybackMeses">12</span>
                <span style="font-size: 24px;">meses</span>
            </div>
        </div>

        <!-- TABELA COMPARATIVA -->
        <h2 style="margin: 45px 0 20px; color: var(--primary); font-size: 24px; display: flex; align-items: center; gap: 10px;">
            <span>🔍</span> Comparativo TCO Detalhado · <span id="userCountTable">50</span> postos · 5 anos
        </h2>
        <table>
            <thead>
                <tr>
                    <th>Rubrica</th>
                    <th>PC Tradicional (USD)</th>
                    <th>Thin Client (USD)</th>
                    <th>Poupança (USD)</th>
                    <th>% Redução</th>
                </tr>
            </thead>
            <tbody id="tabelaBody">
                <!-- Será preenchido dinamicamente pelo JavaScript -->
            </tbody>
            <tfoot id="tabelaFooter">
                <!-- Será preenchido dinamicamente pelo JavaScript -->
            </tfoot>
        </table>

        <!-- GRÁFICO PAYBACK -->
        <div style="margin: 45px 0 20px; background: white; padding: 30px; border-radius: var(--border-radius-lg); box-shadow: var(--shadow-md);">
            <h3 style="color: var(--primary); margin-bottom: 25px; font-size: 22px; display: flex; align-items: center; gap: 10px;">
                <span>⏳</span> Payback: Fluxo de Caixa Acumulado (Diferencial PC vs TC)
            </h3>
            <div class="payback-graph" id="paybackGraph">
                <!-- Será preenchido dinamicamente pelo JavaScript -->
            </div>
            <div style="margin-top: 25px; padding: 20px; background: var(--gray-50); border-radius: var(--border-radius-md);">
                <span style="font-weight: 700;">✅ Análise de payback:</span> O investimento adicional é recuperado no <strong id="anoPaybackDetalhado">2</strong>º ano.
            </div>
        </div>

        <!-- NOTAS -->
        <div class="notas">
            <strong style="font-size: 16px; color: var(--primary);">📌 Notas do simulador:</strong><br>
            • ✅ <strong>Rede = 2.750 USD</strong> incluída em AMBAS as soluções (switch, router, cablagem).<br>
            • ✅ <strong>Servidores:</strong> 1 servidor a cada 50 utilizadores (ex: 50 users = 1 servidor, 100 users = 2 servidores).<br>
            • ✅ Substituição PC: 2º ciclo no ano 3 (custo de novo equipamento). Thin Client <strong>sem substituição</strong> (vida útil 7+ anos).<br>
            • ✅ Custos anuais calculados por utilizador e multiplicados por <span id="userCountNote">50</span> postos.<br>
            • ✅ Todos os valores em USD. Simulador atualizado em tempo real.
        </div>

        <!-- FOOTER -->
        <div class="footer">
            <div class="footer-brand">
                <span class="pulsar">PULSAR TECH</span>
                <span class="systems">SYSTEMS AND TECHNOLOGIES</span>
                <span style="color: var(--accent);">· ANGOLA ·</span>
            </div>
            <div style="margin-top: 15px;">
                Simulador Estratégico TCO · Versão 2.0 · Todos os direitos reservados © 2026
            </div>
        </div>
    </div>

    <script>
        function formatCurrency(value) {
            return Math.round(value).toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ");
        }

        function calcularTudo() {
            const numUsers = parseInt(document.getElementById('numUsers').value) || 50;
            if (numUsers < 1 || numUsers > 10000) {
                alert('Por favor, insira um número entre 1 e 10.000 utilizadores');
                return;
            }

            // Atualizar contadores
            document.getElementById('userCountTable').textContent = numUsers;
            document.getElementById('userCountNote').textContent = numUsers;

            // ========== PC ==========
            const custoPC = parseFloat(document.getElementById('custoPC').value) || 500;
            const monitorPC = parseFloat(document.getElementById('monitorPC').value) || 105;
            const kbmPC = parseFloat(document.getElementById('kbmPC').value) || 25;
            const redePC = parseFloat(document.getElementById('redePC').value) || 2750;
            const custoPostoPC = custoPC + monitorPC + kbmPC;
            const investPC_inicial = (custoPostoPC * numUsers) + redePC;
            document.getElementById('custoTotalPCDisplay').textContent = formatCurrency(investPC_inicial);

            const licPC = parseFloat(document.getElementById('licPC').value) || 120;
            const manutPC = parseFloat(document.getElementById('manutPC').value) || 150;
            const energPC = parseFloat(document.getElementById('energPC').value) || 90;
            const substPC = parseFloat(document.getElementById('substPC').value) || 500;
            const custoAnualPCOperacional = (licPC + manutPC + energPC) * numUsers;
            document.getElementById('custoAnualPCTotal').textContent = formatCurrency(custoAnualPCOperacional);

            // ========== TC ==========
            const custoTC = parseFloat(document.getElementById('custoTC').value) || 125;
            const monitorTC = parseFloat(document.getElementById('monitorTC').value) || 105;
            const kbmTC = parseFloat(document.getElementById('kbmTC').value) || 25;
            const servidorUnitario = parseFloat(document.getElementById('servidor').value) || 3400;
            const redeTC = parseFloat(document.getElementById('redeTC').value) || 2750;
            
            const custoPostoTC = custoTC + monitorTC + kbmTC;
            const numServidores = Math.ceil(numUsers / 50);
            const custoTotalServidores = servidorUnitario * numServidores;
            const investTC_inicial = (custoPostoTC * numUsers) + custoTotalServidores + redeTC;
            document.getElementById('custoInfraTC').textContent = formatCurrency(investTC_inicial);

            const licTC = parseFloat(document.getElementById('licTC').value) || 30;
            const manutTC = parseFloat(document.getElementById('manutTC').value) || 25;
            const energTC = parseFloat(document.getElementById('energTC').value) || 5;
            const custoAnualTCOperacional = (licTC + manutTC + energTC) * numUsers;
            document.getElementById('custoAnualTCTotal').textContent = formatCurrency(custoAnualTCOperacional);

            // ========== FLUXOS ==========
            const fluxoPC = [investPC_inicial];
            const fluxoTC = [investTC_inicial];
            for (let a = 1; a <= 5; a++) {
                fluxoPC[a] = custoAnualPCOperacional;
                fluxoTC[a] = custoAnualTCOperacional;
            }
            fluxoPC[3] += (custoPostoPC * numUsers); // Substituição no ano 3

            // ========== TCO ==========
            const tcoPC_5 = fluxoPC.reduce((a,b) => a + b, 0);
            const tcoTC_5 = fluxoTC.reduce((a,b) => a + b, 0);
            const poupancaTotal = tcoPC_5 - tcoTC_5;
            const economiaPercentual = ((poupancaTotal / tcoPC_5) * 100).toFixed(1);

            document.getElementById('tcoPC_5y').textContent = formatCurrency(tcoPC_5);
            document.getElementById('tcoTC_5y').textContent = formatCurrency(tcoTC_5);
            document.getElementById('poupancaAbsoluta').textContent = formatCurrency(poupancaTotal);
            document.getElementById('economiaPercentual').textContent = economiaPercentual;

            // ========== ROI ==========
            const diffInvest = investTC_inicial - investPC_inicial;
            let poupancaAcum = 0;
            for (let a = 1; a <= 5; a++) poupancaAcum += (fluxoPC[a] - fluxoTC[a]);
            const roi = diffInvest !== 0 ? 
                Math.round(((poupancaAcum - Math.abs(diffInvest)) / Math.abs(diffInvest)) * 100) : 
                0;
            document.getElementById('roiPercent').textContent = roi;

            // ========== PAYBACK ==========
            let acumulado = -diffInvest;
            let paybackMeses = 0;
            let anoPayback = 0;
            let acumuladoAnterior = acumulado;
            
            if (acumulado < 0) {
                for (let a = 1; a <= 5; a++) {
                    const poupancaAno = fluxoPC[a] - fluxoTC[a];
                    acumulado += poupancaAno;
                    if (acumulado >= 0 && paybackMeses === 0) {
                        const fracao = (0 - acumuladoAnterior) / poupancaAno;
                        paybackMeses = Math.round((a - 1) * 12 + fracao * 12);
                        anoPayback = a;
                        break;
                    }
                    acumuladoAnterior = acumulado;
                }
            }
            
            document.getElementById('paybackMeses').textContent = paybackMeses || '0';
            document.getElementById('anoPaybackDetalhado').textContent = anoPayback || '0';

            // ========== TABELA DETALHADA ==========
            const rubricas = [
                {
                    nome: `Aquisição (hardware + periféricos + REDE + ${numServidores} servidor(es))`,
                    pc: investPC_inicial,
                    tc: investTC_inicial
                },
                {
                    nome: "Licenciamento (5 anos)",
                    pc: licPC * numUsers * 5,
                    tc: licTC * numUsers * 5
                },
                {
                    nome: "Manutenção (5 anos)",
                    pc: manutPC * numUsers * 5,
                    tc: manutTC * numUsers * 5
                },
                {
                    nome: "Consumo energético (5 anos)",
                    pc: energPC * numUsers * 5,
                    tc: energTC * numUsers * 5
                },
                {
                    nome: "Substituição 2º ciclo (ano 3)",
                    pc: substPC * numUsers,
                    tc: 0
                }
            ];

            const tbody = document.getElementById('tabelaBody');
            tbody.innerHTML = '';
            
            rubricas.forEach(r => {
                const poup = r.pc - r.tc;
                const perc = r.pc > 0 ? ((poup / r.pc) * 100).toFixed(1) : '0.0';
                tbody.innerHTML += `<tr>
                    <td>${r.nome}</td>
                    <td class="valor">${formatCurrency(r.pc)}</td>
                    <td class="valor">${formatCurrency(r.tc)}</td>
                    <td class="poupanca">${formatCurrency(poup)}</td>
                    <td>${perc}%</td>
                </tr>`;
            });

            // ========== FOOTER DA TABELA ==========
            const somaPC = rubricas.reduce((acc, r) => acc + r.pc, 0);
            const somaTC = rubricas.reduce((acc, r) => acc + r.tc, 0);
            const poupancaTotalTabela = somaPC - somaTC;
            const percTotal = ((poupancaTotalTabela / somaPC) * 100).toFixed(1);
            
            document.getElementById('tabelaFooter').innerHTML = `
                <tr style="background: var(--gray-100); font-size: 16px; font-weight: 800;">
                    <td><strong>TOTAL 5 ANOS</strong></td>
                    <td><strong>${formatCurrency(somaPC)} USD</strong></td>
                    <td><strong>${formatCurrency(somaTC)} USD</strong></td>
                    <td><strong>${formatCurrency(poupancaTotalTabela)} USD</strong></td>
                    <td><strong>${percTotal}%</strong></td>
                </tr>
            `;

            // ========== GRÁFICO PAYBACK ==========
            let diff = investTC_inicial - investPC_inicial;
            let acc = -diff;
            let html = '';
            
            for (let a = 0; a <= 5; a++) {
                if (a > 0) acc += (fluxoPC[a] - fluxoTC[a]);
                const status = acc >= 0 ? 'positive' : 'negative';
                const statusText = acc >= 0 ? 'POSITIVO ✓' : 'NEGATIVO ✗';
                const corBg = acc >= 0 ? 'var(--success-light)' : 'var(--danger-light)';
                const corText = acc >= 0 ? 'var(--success)' : 'var(--danger)';
                
                html += `<div class="graph-item" style="background: ${corBg}; border-color: ${corText};">
                    <div class="graph-year">Ano ${a}</div>
                    <div class="graph-value" style="color: ${corText};">${formatCurrency(acc)} USD</div>
                    <div class="graph-status ${status}" style="background: white; color: ${corText};">${statusText}</div>
                </div>`;
            }
            document.getElementById('paybackGraph').innerHTML = html;
        }

        // ========== EVENTOS ==========
        document.addEventListener('DOMContentLoaded', function() {
            calcularTudo();
            
            document.getElementById('calcularBtn').addEventListener('click', calcularTudo);
            
            let timeout;
            document.querySelectorAll('input[type="number"]').forEach(input => {
                input.addEventListener('input', function() {
                    clearTimeout(timeout);
                    timeout = setTimeout(calcularTudo, 400);
                });
            });
            
            document.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') calcularTudo();
            });
        });
    </script>
</body>
</html>
