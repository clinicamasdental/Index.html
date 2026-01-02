<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>masdental (+dental) | Clínica Dental</title>

<style>
  :root{
    --gris:#4f4f4f;
    --gris-claro:#e8e8e8;
    --arena:#e6d8c3;
    --blanco:#ffffff;
    --acento:#8b7b6a;
  }

  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family: "Segoe UI", Arial, sans-serif;
    color:#333;
    background: var(--blanco);
  }

  header{
    background: linear-gradient(to bottom, var(--arena), var(--blanco));
    padding: 18px 24px;
    position: sticky;
    top:0;
    z-index: 99;
    border-bottom:1px solid var(--gris-claro);
  }

  .logo{
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--gris);
  }
  .logo span{color: var(--acento)}

  nav{
    display:flex;
    gap:18px;
    margin-top:10px;
    flex-wrap:wrap;
  }
  nav a{
    text-decoration:none;
    color: var(--gris);
    font-size:.95rem;
  }

  .hero{
    padding: 60px 24px;
    text-align:center;
    background: var(--gris-claro);
  }
  .hero h1{
    margin:0 0 12px;
    color: var(--gris);
  }

  .btn{
    background: var(--acento);
    color:white;
    border:none;
    padding: 12px 20px;
    border-radius:4px;
    cursor:pointer;
  }

  section{
    padding:60px 24px;
    max-width:1100px;
    margin:auto;
  }

  .grid{
    display:grid;
    gap:22px;
  }
  @media (min-width: 760px){
    .grid-3{grid-template-columns:repeat(3,1fr);}
  }

  .card{
    background:white;
    border:1px solid var(--gris-claro);
    border-radius:8px;
    overflow:hidden;
  }
  .card img{
    width:100%;
    height:200px;
    object-fit:cover;
    background: var(--arena);
  }
  .card h3{margin:16px;}
  .card p{margin:0 16px 18px;}

  .form-box{
    background: var(--arena);
    padding:24px;
    border-radius:8px;
  }
  label{display:block;margin:10px 0 4px;}
  input, select, textarea{
    width:100%;
    padding:10px;
    border-radius:4px;
    border:1px solid #bbb;
    font-size:.95rem;
  }

  footer{
    background: var(--gris);
    color:white;
    text-align:center;
    padding:20px;
    font-size:.9rem;
  }
</style>
</head>

<body>

<header>
  <div class="logo">masdental <span>(+dental)</span></div>
  <nav>
    <a href="#especialidades">Especialidades</a>
    <a href="#equipo">Nuestro equipo</a>
    <a href="#cita">Pedir cita</a>
    <a href="#contacto">Contacto</a>
  </nav>
</header>

<section class="hero">
  <h1>Tu sonrisa, en las mejores manos</h1>
  <p>Implantes y ortodoncia con tecnología moderna, comodidad y resultados naturales.</p>
  <a href="#cita"><button class="btn">Reservar cita</button></a>
</section>

<section id="especialidades">
  <h2>Especialidades</h2>

  <div class="grid grid-3">

    <!-- PRIORIDAD: IMPLANTES -->
    <div class="card">
      <img src="https://images.unsplash.com/photo-1606813902734-1df1baf0c2cd?auto=format&fit=crop&w=1200&q=60" alt="Implantes dentales">
      <h3>Implantes dentales</h3>
      <p>Soluciones fijas y estables que sustituyen piezas perdidas, con un acabado natural y duradero.</p>
    </div>

    <!-- PRIORIDAD: ORTODONCIA -->
    <div class="card">
      <img src="https://images.unsplash.com/photo-1606811841689-23df8f1c5a7b?auto=format&fit=crop&w=1200&q=60" alt="Ortodoncia">
      <h3>Ortodoncia</h3>
      <p>Alineadores transparentes y brackets estéticos para una sonrisa alineada sin renunciar a la estética.</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1629909613654-28e1a9b6a5c0?auto=format&fit=crop&w=1200&q=60" alt="Higiene dental">
      <h3>Higiene y prevención</h3>
      <p>Limpiezas profesionales y revisiones periódicas para mantener tu boca sana.</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a3?auto=format&fit=crop&w=1200&q=60" alt="Estética dental">
      <h3>Estética dental</h3>
      <p>Carillas y blanqueamientos para mejorar el color, forma y armonía de tu sonrisa.</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1609840114035-3c5d1820e5de?auto=format&fit=crop&w=1200&q=60" alt="Odontopediatría">
      <h3>Odontopediatría</h3>
      <p>Atención específica para niños, con un entorno tranquilo y adaptado.</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1629904853893-c2c8981a4b40?auto=format&fit=crop&w=1200&q=60" alt="Endodoncia">
      <h3>Endodoncia</h3>
      <p>Tratamientos para salvar piezas afectadas y evitar extracciones innecesarias.</p>
    </div>

  </div>
</section>

<section id="equipo">
  <h2>Nuestro equipo</h2>
  <p>Un equipo cercano, en continua formación y apoyado en tecnología de última generación.</p>
</section>

<section id="cita">
  <h2>Pide tu cita</h2>
  <div class="form-box">
    <form>
      <label>Nombre y apellidos</label>
      <input type="text" required>

      <label>Teléfono</label>
      <input type="tel" required>

      <label>Email</label>
      <input type="email" required>

      <label>Especialidad de interés</label>
      <select required>
        <option value="">Selecciona…</option>
        <option>Implantes dentales</option>
        <option>Ortodoncia</option>
        <option>Higiene y prevención</option>
        <option>Estética dental</option>
        <option>Odontopediatría</option>
        <option>Endodoncia</option>
      </select>

      <label>Mensaje / horario preferido</label>
      <textarea rows="4"></textarea>

      <br><br>
      <button class="btn" type="submit">Solicitar cita</button>
    </form>
  </div>
</section>

<section id="contacto">
  <h2>Contacto</h2>
  <p><strong>Dirección:</strong> Calle Timanfaya 47</p>
  <p><strong>Teléfono:</strong> 631 370 222</p>
  <p><strong>Email:</strong> clinicadental@masdental.com</p>
</section>

<footer>
  © masdental (+dental). Todos los derechos reservados.
</footer>

</body>
</html>
