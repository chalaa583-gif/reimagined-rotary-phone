<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ethiopian University Exit Exam Hub - 2015 to 2018 E.C. Archive</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #006b3f, #004d2c);
            color: #fff;
            padding: 1.1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        header h1 {
            font-size: 1.35rem;
            letter-spacing: 0.5px;
        }
        nav {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s;
        }
        nav a:hover {
            color: #fcd116;
        }
        .login-nav-btn {
            background: #fcd116;
            color: #111 !important;
            padding: 6px 14px;
            border-radius: 5px;
            font-weight: bold !important;
            cursor: pointer;
            border: none;
        }
        .login-nav-btn:hover {
            background: #e6b800;
        }
        .hero {
            background: #fff;
            text-align: center;
            padding: 3.5rem 5%;
            border-bottom: 4px solid #fcd116;
        }
        .hero h2 {
            font-size: 2.1rem;
            color: #006b3f;
            margin-bottom: 1rem;
        }
        .hero p {
            max-width: 750px;
            margin: 0 auto 1.8rem;
            color: #555;
            font-size: 1.05rem;
        }
        .btn {
            display: inline-block;
            background: #006b3f;
            color: #fff;
            padding: 12px 24px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            cursor: pointer;
            border: none;
            font-size: 1rem;
            transition: background 0.3s;
        }
        .btn:hover {
            background: #004d2c;
        }
        .btn-gold {
            background: #e6b800;
            color: #111;
        }
        .btn-gold:hover {
            background: #cca300;
        }
        .btn-whatsapp {
            background: #25D366;
            color: #fff;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            margin-top: 10px;
            margin-right: 10px;
        }
        .btn-telegram {
            background: #0088cc;
            color: #fff;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            margin-top: 10px;
        }
        .container {
            max-width: 1150px;
            margin: 2.5rem auto;
            padding: 0 5%;
        }
        .section-title {
            text-align: center;
            font-size: 1.8rem;
            color: #222;
            margin-bottom: 1.5rem;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .card {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid #006b3f;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .card:hover {
            transform: translateY(-3px);
        }
        .card.featured-nursing {
            border-top: 5px solid #d9534f;
            background: #fffdfd;
        }
        .card h3 {
            color: #006b3f;
            margin-bottom: 0.5rem;
        }
        .card.featured-nursing h3 {
            color: #c9302c;
        }
        /* Year-by-Year Archive */
        .filter-bar {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            margin-bottom: 2rem;
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
            align-items: center;
        }
        .filter-bar select {
            padding: 10px 15px;
            border-radius: 5px;
            border: 1px solid #ccc;
            font-size: 1rem;
            min-width: 240px;
        }
        .year-group {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border-left: 6px solid #006b3f;
        }
        .year-group h3 {
            color: #006b3f;
            margin-bottom: 1rem;
            font-size: 1.35rem;
            border-bottom: 1px solid #eee;
            padding-bottom: 8px;
        }
        .round-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 15px;
        }
        .round-card {
            background: #f9fbfa;
            padding: 1.2rem;
            border-radius: 6px;
            border: 1px solid #e0e8e4;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 10px;
        }
        .badge-free {
            background: #d4edda;
            color: #155724;
            padding: 3px 8px;
            border-radius: 4px;
            font-size: 0.8rem;
            font-weight: bold;
            display: inline-block;
            width: fit-content;
        }
        /* Quiz Section */
        .quiz-box {
            background: #fff;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            max-width: 850px;
            margin: 0 auto;
        }
        .question-block {
            margin-bottom: 1.8rem;
            padding-bottom: 1.2rem;
            border-bottom: 1px solid #eee;
        }
        .option {
            display: block;
            background: #f0f4f3;
            padding: 10px 14px;
            margin: 8px 0;
            border-radius: 5px;
            cursor: pointer;
            border: 1px solid #ddd;
        }
        .option:hover {
            background: #e0ece9;
        }
        .locked-banner {
            background: linear-gradient(135deg, #fff8e1, #ffecb3);
            border: 2px dashed #e6b800;
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
            margin-top: 2rem;
        }
        .unlocked-section {
            display: none;
            background: #eef9f1;
            border: 2px solid #006b3f;
            padding: 1.8rem;
            border-radius: 8px;
            margin-top: 2rem;
        }
        /* Payment Section */
        .payment-box {
            background: #fff;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            max-width: 750px;
            margin: 0 auto;
            border-top: 5px solid #e6b800;
        }
        .account-details {
            background: #f8f9fa;
            border: 1px solid #dee2e6;
            padding: 1.2rem;
            border-radius: 6px;
            margin: 1rem 0;
        }
        .account-details p {
            margin: 6px 0;
            font-size: 1.05rem;
        }
        .form-group {
            margin-bottom: 1rem;
        }
        .form-group label {
            display: block;
            font-weight: bold;
            margin-bottom: 5px;
        }
        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 1rem;
        }
        .direct-chat-box {
            margin-top: 1.5rem;
            padding-top: 1.5rem;
            border-top: 1px solid #eee;
            text-align: center;
        }
        /* Modal */
        .modal {
            display: none;
            position: fixed;
            z-index: 200;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.6);
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background: #fff;
            padding: 2rem;
            border-radius: 8px;
            width: 90%;
            max-width: 420px;
            position: relative;
            border-top: 5px solid #006b3f;
        }
        .close-btn {
            position: absolute;
            top: 10px;
            right: 15px;
            font-size: 1.5rem;
            cursor: pointer;
            color: #666;
        }
        footer {
            background: #222;
            color: #ccc;
            text-align: center;
            padding: 2rem 5%;
            margin-top: 4rem;
        }
        @media (max-width: 650px) {
            header {
                flex-direction: column;
                text-align: center;
                gap: 10px;
            }
            nav {
                justify-content: center;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>🇪🇹 Ethiopian Exit Exam Hub</h1>
        <nav>
            <a href="#departments">Departments</a>
            <a href="#exams">2015–2018 Exams</a>

        
