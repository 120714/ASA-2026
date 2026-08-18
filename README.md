<!DOCTYPE html>
<html lang="el">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Α.Σ.Α. | Αθλητικός Σύλλογος Αθηνών</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #050505;
            color: white;
        }

        header {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;

            background:
                linear-gradient(rgba(0,0,0,0.72), rgba(0,0,0,0.85)),
                url("acropolis.jpg");

            background-size: cover;
            background-position: center;
        }

        .logo {
            width: 250px;
            max-width: 80%;
            margin-bottom: 25px;
        }

        h1 {
            font-size: 70px;
            color: #d4af37;
            letter-spacing: 8px;
        }

        h2 {
            font-size: 28px;
            margin-top: 10px;
        }

        .motto {
            margin-top: 25px;
            font-size: 24px;
            color: #d4af37;
            font-weight: bold;
        }

        .year {
            margin-top: 10px;
            font-size: 18px;
        }

        nav {
            position: absolute;
            top: 0;
            width: 100%;
            padding: 20px;
            background: rgba(0,0,0,0.75);
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #d4af37;
        }

        .button {
            display: inline-block;
            margin-top: 30px;
            padding: 15px 35px;
            background: #d4af37;
            color: black;
            text-decoration: none;
            font-weight: bold;
            border-radius: 8px;
        }

        .button:hover {
            background: white;
        }

        section {
            padding: 70px 20px;
            text-align: center;
        }

        section h2 {
            color: #d4af37;
            margin-bottom: 20px;
        }

        footer {
            background: #000;
            border-top: 2px solid #d4af37;
            padding: 25px;
            text-align: center;
            color: #d4af37;
        }

        @media (max-width: 600px) {
            h1 {
                font-size: 48px;
            }

            h2 {
                font-size: 21px;
            }

            .motto {
                font-size: 18px;
            }

            nav a {
                margin: 0 5px;
                font-size: 13px;
            }
        }
    </style>
</head>

<body>

    <header>

        <nav>
            <a href="#home">Αρχική</a>
            <a href="#history">Ιστορία</a>
            <a href="#team">Ομάδα</a>
            <a href="#news">Νέα</a>
            <a href="#contact">Επικοινωνία</a>
        </nav>

        <!-- Το αρχείο του εμβλήματος πρέπει να λέγεται logo.png -->
        <img src="logo.png" alt="Έμβλημα Α.Σ.Α." class="logo">

        <h1>Α.Σ.Α.</h1>

        <h2>Αθλητικός Σύλλογος Αθηνών</h2>

        <p class="motto">
            «Από την Ακρόπολη... στην κορυφή!»
        </p>

        <p class="year">Ιδρύθηκε το 2026</p>

        <a href="#history" class="button">
            ΓΝΩΡΙΣΕ ΤΗΝ Α.Σ.Α.
        </a>

    </header>

    <section id="history">
        <h2>Η Ιστορία μας</h2>

        <p>
            Η Αθλητικός Σύλλογος Αθηνών (Α.Σ.Α.) ιδρύθηκε το 2026
            με όραμα να εκπροσωπήσει την Αθήνα στο ποδόσφαιρο.
        </p>
    </section>

    <section id="team">
        <h2>Η Ομάδα</h2>

        <p>
            ⚽ Πρώτη ομάδα &nbsp; | &nbsp;
            🏆 Ακαδημίες &nbsp; | &nbsp;
            👕 Εμφανίσεις
        </p>
    </section>

    <section id="news">
        <h2>Τελευταία Νέα</h2>

        <p>
            Καλώς ήρθατε στην επίσημη ιστοσελίδα της Α.Σ.Α.
        </p>
    </section>

    <section id="contact">
        <h2>Επικοινωνία</h2>

        <p>
            📍 Αθήνα, Ελλάδα
        </p>
    </section>
    ASA2026/
├── index.html
├── logo.png
└── acropolis.jpg

    <footer>
        © 2026 Αθλητικός Σύλλογος Αθηνών (Α.Σ.Α.)
    </footer>
