<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Société Brillance Propreté</title>
  <style>
    :root {
      --bleu: #0f4c81;
      --bleu-fonce: #093256;
      --turquoise: #17a2b8;
      --fond: #f4f7fa;
      --carte: #ffffff;
      --texte: #1f2933;
      --muted: #52606d;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: var(--fond);
      color: var(--texte);
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, var(--bleu), var(--turquoise));
      color: #ffffff;
      padding: 48px 20px;
      text-align: center;
    }

    header h1 {
      font-size: 2rem;
      margin-bottom: 10px;
    }

    header p {
      font-size: 1.1rem;
      max-width: 600px;
      margin: 0 auto 22px;
      opacity: 0.95;
    }

    .btn {
      display: inline-block;
      background-color: #ffffff;
      color: var(--bleu-fonce);
      text-decoration: none;
      font-weight: bold;
      padding: 12px 24px;
      border-radius: 6px;
    }

    .btn:hover {
      background-color: #e6f0f8;
    }

    main {
      max-width: 900px;
      margin: -24px auto 40px;
      padding: 0 20px;
    }

    .grille {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-bottom: 24px;
    }

    .carte {
      background-color: var(--carte);
      border-radius: 10px;
      padding: 24px;
      box-shadow: 0 6px 18px rgba(15, 76, 129, 0.08);
    }

    .carte h2 {
      color: var(--bleu);
      font-size: 1.2rem;
      margin-bottom: 10px;
    }

    .contact-box {
      background-color: var(--carte);
      border-left: 5px solid var(--bleu);
      border-radius: 10px;
      padding: 24px;
      box-shadow: 0 6px 18px rgba(15, 76, 129, 0.08);
    }

    .contact-box h2 {
      color: var(--bleu);
      margin-bottom: 8px;
    }

    .contact-box a {
      color: var(--bleu);
      font-weight: bold;
      text-decoration: none;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
      padding: 20px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Société Brillance Propreté</h1>
    <p>Nettoyage à domicile et des bureaux — des espaces sains, propres et accueillants.</p>
    <a class="btn" href="mailto:societebrillanceproprete@gmail.com?subject=Demande%20de%20devis">
      Demander un devis
    </a>
  </header>

  <main>
    <div class="grille">
      <section class="carte">
        <h2>Nettoyage à domicile</h2>
        <p>Entretien régulier ou grand nettoyage pour appartements, maisons et villas.</p>
      </section>

      <section class="carte">
        <h2>Nettoyage de bureaux</h2>
        <p>Intervention discrète et soignée pour commerces, cabinets et entreprises.</p>
      </section>

      <section class="carte">
        <h2>Fin de chantier</h2>
        <p>Remise en état complète après travaux, rénovation ou déménagement.</p>
      </section>
    </div>

    <section class="contact-box">
      <h2>Contact</h2>
      <p>
        Email :
        <a href="mailto:societebrillanceproprete@gmail.com">societebrillanceproprete@gmail.com</a>
      </p>
    </section>
  </main>

  <footer>
    &copy; 2026 Société Brillance Propreté — Tous droits réservés.
  </footer>
</body>
</html>
