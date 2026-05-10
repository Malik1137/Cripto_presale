<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BTC King Presale</title>
    <style>
        /* Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #0b0b1e;
            color: #ffffff;
        }

        /* Navigation Menu Bar */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 8%;
            background-color: rgba(11, 11, 30, 0.95);
            border-bottom: 1px solid #1f1f3a;
            position: fixed;
            width: 100%;
            top: 0;
            left: 0;
            z-index: 1000;
        }
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #00ffcc;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .nav-links {
            display: flex;
            list-style: none;
            gap: 30px;
        }
        .nav-links a {
            color: #a0a0c0;
            text-decoration: none;
            font-size: 16px;
            transition: color 0.3s;
        }
        .nav-links a:hover {
            color: #00ffcc;
        }

        /* Right Side Button (Connect Wallet) */
        .connect-btn {
            background: linear-gradient(135deg, #00ffcc, #0099ff);
            color: #0b0b1e;
            border: none;
            padding: 10px 20px;
            border-radius: 25px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .connect-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 255, 204, 0.4);
        }

        /* Hero / Presale Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 0 20px;
            text-align: center;
            margin-top: 80px;
        }
        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            background: linear-gradient(to right, #ffffff, #00ffcc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hero p {
            color: #a0a0c0;
            font-size: 18px;
            margin-bottom: 30px;
            max-width: 600px;
        }

        /* Responsive Mobile Menu */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            .navbar {
                padding: 15px 5%;
            }
            .hero h1 {
                font-size: 32px;
            }
        }
    </style>
</head>
<body>

    <header class="navbar">
        <a href="#" class="logo">👑 BTC King</a>
        <nav>
            <ul class="nav-links">
                <li><a href="#about">About</a></li>
                <li><a href="#tokenomics">Tokenomics</a></li>
                <li><a href="#roadmap">Roadmap</a></li>
                <li><a href="#whitepaper">Whitepaper</a></li>
            </ul>
        </nav>
        <button class="connect-btn" onclick="connectWallet()">Connect Wallet</button>
    </header>

    <section class="hero">
        <h1>Welcome to BTC King Presale</h1>
        <p>Buy $BTCKING early at the lowest price. Connect your Web3 wallet to participate in the active round.</p>
        <button class="connect-btn" style="padding: 15px 35px; font-size: 18px;" onclick="connectWallet()">Join Presale</button>
    </section>

    <script>
        async function connectWallet() {
            if (window.ethereum) {
                try {
                    const accounts = await window.ethereum.request({ method: 'eth_requestAccounts' });
                    const account = accounts[0];
                    alert("Wallet Connected: " + account.substring(0, 6) + "..." + account.substring(account.length - 4));
                    
                    const btns = document.querySelectorAll('.connect-btn');
                    btns.forEach(btn => {
                        btn.innerText = account.substring(0, 6) + "..." + account.substring(account.length - 4);
                    });
                } catch (error) {
                    console.error("User denied account access", error);
                }
            } else {
                alert("Metamask or Web3 Wallet not found! Please install Metamask extension.");
            }
        }
    </script>
</body>
</html># index.html