<html lang="pt-BR">
 <head> 
  <meta charset="UTF-8"> 
  <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
  <title>Flor de véu | Grinaldas Artesanais Personalizadas</title> 
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;700&amp;family=Playfair+Display:wght@400;700&amp;display=swap" rel="stylesheet"> 
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"> 
  <style>
      /* General styles */
      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }
      body {
        font-family: 'Montserrat', sans-serif;
        
        color: #000000;
        background-color: #FFFFFF;
        line-height: 1.6;
      }
      /* Top banner for free shipping */
      .top-bar {
        
        background-color: #FFFFFF;
        color: #000000;
        text-align: center;
        padding: 12px 0;
        font-size: 0.9rem;
        letter-spacing: 0.5px;
        font-weight: 600;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
      }
      /* Logo / navigation */
      .nav-bar {
        
        background-color: #FFFFFF;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
        padding: 15px 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        position: sticky;
        top: 0;
        z-index: 100;
      }
      .nav-bar h1 {
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        
        color: #000000; 
        
        
        font-weight: 700;
      }
      .nav-icons {
        display: flex;
        gap: 20px;
        align-items: center;
      }
      .nav-icons a {
        color: #000000;
        font-size: 1.3rem;
        text-decoration: none;
        transition: color 0.3s ease;
      }
      .nav-icons a:hover {
        color: #000000;
      }
.cart-badge {
        background-color: #000000;
        color: #FFFFFF;
        border-radius: 50%;
        width: 24px;
        height: 24px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 0.75rem;
        font-weight: bold;
        position: absolute;
        top: -8px;
        right: -8px;
      }
      /* Slider styles */
      .slider {
        position: relative;
        width: 100%;
        overflow: hidden;
        
        background-color: #FFFFFF;
      }
      .slide-container {
        display: flex;
        transition: transform 0.6s ease-in-out;
      }
      .slide {
        flex: 0 0 100%;
        max-width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        min-height: 500px;
      }
      .slide img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: top center;
        display: block;
      }
      .slider button {
        position: absolute;
        top: 50%;
        transform: translateY(-50%);
        z-index: 2;
        background-color: #FFFFFF;
        border: none;
        color: #000000;
        padding: 12px 16px;
        font-size: 1.5rem;
        line-height: 1;
        cursor: pointer;
        border-radius: 50%;
        transition: background 0.2s ease;
      }
      .slider button:hover {
        background-color: #FFFFFF;
      }
      .slider .prev {
        left: 16px;
      }
      .slider .next {
        right: 16px;
      }

      /* Layout container */
      .container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 0 20px;
      }

      /* About section */
      .about {
        background-color: #FFFFFF;
        padding: 80px 0;
        text-align: center;
        color: #000000;
      }
      .about h2 {
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 20px;
        position: relative;
        display: inline-block;
        padding-bottom: 15px;
        
        color: #000000; 
        
        
      }
      .about h2::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background-color: #FFFFFF;
      }
      .about p {
        max-width: 700px;
        margin: 30px auto 0;
        font-size: 1rem;
        line-height: 1.8;
        color: #000000;
      }

      /* Gallery section */
      .gallery {
        background-color: #FFFFFF;
        padding: 80px 0;
      }
      .gallery h2 {
        text-align: center;
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 15px;
        position: relative;
        display: inline-block;
        width: 100%;
        padding-bottom: 15px;
        color: #000000; 
        
        
      }
      .gallery h2::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background-color: #FFFFFF;
      }
      .gallery-subtitle {
        text-align: center;
        font-size: 1.1rem;
        color: #000000;
        margin-bottom: 50px;
        font-style: italic;
      }
      .gallery .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 30px;
      }
      .gallery .grid-item {
        background-color: #FFFFFF;
        overflow: hidden;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        transition: transform 0.3s ease, box-shadow 0.3s ease;
        display: flex;
        flex-direction: column;
      }
      .gallery .grid-item:hover {
        transform: translateY(-8px);
        box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
      }
      .gallery .grid-item img {
        width: 100%;
        height: 320px;
        object-fit: cover;
        object-position: center;
        display: block;
      }
      .product-info {
        padding: 20px;
        flex-grow: 1;
        display: flex;
        flex-direction: column;
      }
      .product-name {
        font-size: 1.1rem;
        font-weight: 600;
        
        color: #000000;
        margin-bottom: 10px;
        min-height: 40px;
        display: flex;
        align-items: center;
      }
      .product-price {
        
        font-size: 1.4rem;
        font-weight: 700;
        color: #000000;
        margin-bottom: 5px;
      }
      .product-installment {
        font-size: 0.85rem;
        color: #000000;
        margin-bottom: 15px;
      }
      .product-actions {
        display: flex;
        gap: 10px;
        margin-top: auto;
      }
      .btn-personalize {
        flex: 1;
        
        background-color: #000000;
        color: #FFFFFF;
        padding: 12px;
        border: none;
        border-radius: 6px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s ease;
        font-size: 0.9rem;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        text-decoration: none;
      }
      .btn-personalize:hover {
        transform: scale(1.05);
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
      }
      .btn-personalize i {
        font-size: 1rem;
        
        color: #000000;
      }

      /* Ajuste específico para o ícone do WhatsApp dentro do botão de personalização */
      .btn-personalize .fa-whatsapp {
        color: #FFFFFF;
      }

      /* Information section */
      .information {
        background-color: #FFFFFF;
        padding: 80px 0;
        color: #000000;
      }
      .information h2 {
        text-align: center;
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 50px;
        position: relative;
        display: inline-block;
        width: 100%;
        padding-bottom: 15px;
        color: #000000; 
        
        
      }
      .information h2::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background-color: #FFFFFF;
      }
      .information h3 {
        font-size: 1.4rem;
        color: #000000;
        margin-top: 30px;
        margin-bottom: 15px;
        text-align: center;
      }
      .information p {
        max-width: 800px;
        margin: 0 auto 15px;
        font-size: 1rem;
        line-height: 1.8;
        color: #000000;
      }
      .information ul {
        max-width: 800px;
        margin: 0 auto;
        padding-left: 20px;
        font-size: 1rem;
        line-height: 1.8;
        color: #000000;
      }
      .information ul li {
        margin-bottom: 12px;
      }

      /* Client results slider */
      .client-slider {
        background-color: #FFFFFF;
        padding: 80px 0;
        position: relative;
        overflow: hidden;
      }
      .client-slider h2 {
        text-align: center;
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 50px;
        position: relative;
        display: inline-block;
        width: 100%;
        padding-bottom: 15px;
        color: #000000; 
        
        
      }
      .client-slider h2::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background-color: #FFFFFF;
      }
      .results-slider-wrapper {
        position: relative;
        width: 100%;
        overflow: hidden;
        /* Fundo claro para os slides de resultados */
        background-color: #FFFFFF;
        border-radius: 12px;
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
      }
      .results-slide-container {
        display: flex;
        transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
      }
      .results-slide {
        flex: 0 0 100%;
        max-width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        min-height: 500px;
      }
      .results-slide img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: top center;
        display: block;
      }
      .results-prev,
      .results-next {
        position: absolute;
        top: 50%;
        transform: translateY(-50%);
        z-index: 2;
        background-color: #FFFFFF;
        border: none;
        color: #000000;
        padding: 12px 16px;
        font-size: 1.5rem;
        line-height: 1;
        cursor: pointer;
        border-radius: 50%;
        transition: all 0.3s ease;
      }
      .results-prev:hover,
      .results-next:hover {
        background-color: #FFFFFF;
        transform: translateY(-50%) scale(1.1);
      }
      .results-prev {
        left: 16px;
      }
      .results-next {
        right: 16px;
      }
      .client-slide-container {
        display: flex;
        transition: transform 0.6s ease-in-out;
      }
      .client-slide {
        flex: 0 0 100%;
        max-width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        min-height: 400px;
      }
      .client-slide img {
        width: 100%;
        height: auto;
        max-height: 500px;
        object-fit: contain;
        object-position: center;
        display: block;
        padding: 20px;
      }
      .client-slider button {
        position: absolute;
        top: 50%;
        transform: translateY(-50%);
        z-index: 2;
        background: rgba(140, 90, 70, 0.7);
        border: none;
        color: #000000;
        padding: 8px 12px;
        font-size: 1.3rem;
        cursor: pointer;
        border-radius: 50%;
        transition: background 0.2s ease;
      }
      .client-slider button:hover {
        background: rgba(140, 90, 70, 0.9);
      }
      .client-slider .client-prev {
        left: 16px;
      }
      .client-slider .client-next {
        right: 16px;
      }

      /* Features section */
      .features {
        background-color: #FFFFFF;
        padding: 80px 0;
        text-align: center;
      }
      .features h2 {
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 50px;
        position: relative;
        display: inline-block;
        width: 100%;
        padding-bottom: 15px;
        color: #000000; 
        
        
      }
      .features h2::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 60px;
        height: 3px;
        background-color: #FFFFFF;
      }
      .feature-grid {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 30px;
      }
      .feature-item {
        flex: 1 1 250px;
        max-width: 300px;
        /* Fundo claro para destacar os recursos */
        background-color: #FFFFFF;
        padding: 30px 20px;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        transition: transform 0.3s ease;
      }
      .feature-item:hover {
        transform: translateY(-5px);
      }
      .feature-icon {
        font-size: 2.5rem;
        color: #000000;
        margin-bottom: 15px;
      }
      .feature-item h3 {
        font-size: 1.3rem;
        color: #000000;
        margin-bottom: 10px;
      }
      .feature-item p {
        font-size: 0.95rem;
        color: #000000;
        line-height: 1.6;
      }

      /* Call to action section */
      .cta {
        /* Seção de chamada com gradiente dourado */
        color: #000000;
        padding: 80px 0;
        text-align: center;
      }
      .cta h2 {
        font-family: 'Playfair Display', serif;
        font-size: 2.2rem;
        margin-bottom: 20px;
        font-weight: 700;
        /* Texto escuro para melhor contraste sobre o gradiente da seção */
        color: #000000;
        /* Removido o gradiente no texto para melhorar a visibilidade */
        background: none;
        -webkit-background-clip: initial;
        -webkit-text-fill-color: initial;
      }
      .cta p {
        max-width: 600px;
        margin: 0 auto 30px;
        font-size: 1.1rem;
        line-height: 1.8;
        color: #000000;
      }
      .cta .btn {
        display: inline-block;
        /* Botão de chamada com cor mais viva */
        background-color: #FFFFFF;
        color: #000000;
        padding: 15px 40px;
        border-radius: 6px;
        font-weight: 700;
        text-decoration: none;
        transition: all 0.3s ease;
        font-size: 1rem;
      }
      .cta .btn:hover {
        background-color: #FFFFFF;
        color: #000000;
        transform: scale(1.05);
      }

      /* Trust section */
      .trust-section {
        /* Fundo claro para a seção de confiança */
        background-color: #FFFFFF;
        padding: 40px 0;
        text-align: center;
        border-top: 1px solid #8F774A;
      }
      .trust-icons {
        display: flex;
        justify-content: center;
        gap: 40px;
        flex-wrap: wrap;
      }
      .trust-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 10px;
      }
      .trust-icon {
        font-size: 2rem;
        color: #000000;
      }
      .trust-text {
        font-size: 0.9rem;
        color: #000000;
        font-weight: 600;
      }

      /* Modal styles */
      .modal {
        display: none;
        position: fixed;
        z-index: 1000;
        left: 0;
        top: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.5);
        animation: fadeIn 0.3s ease;
        overflow-y: auto; /* Permite a rolagem do modal inteiro se o conteúdo for muito grande */
        -webkit-overflow-scrolling: touch; /* Melhora a rolagem em iOS */
      }
      /* REMOVIDO CÓDIGO CSS DUPLICADO QUE ESTAVA AQUI 
      */
      @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
      }
      .modal-content {
        background-color: #FFFFFF;
        max-height: 90vh; /* Limita a altura do conteúdo do modal */
        overflow-y: auto; /* Permite a rolagem vertical do conteúdo */
        /* Tom mais claro para harmonizar com o fundo geral do site e manter contraste */
        background-color: #FFFFFF;
        margin: 5% auto;
        padding: 40px;
        border-radius: 12px;
        width: 90%;
        max-width: 600px;
        box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6);
        animation: slideIn 0.3s ease;
        color: #000000 !important; /* Texto dourado para melhor legibilidade */

      }
      @keyframes slideIn {
        from {
          transform: translateY(-50px);
          opacity: 0;
        }
        to {
          transform: translateY(0);
          opacity: 1;
        }
      }
      .close {
        color: #000000;
        float: right;
        font-size: 28px;
        font-weight: bold;
        cursor: pointer;
        transition: color 0.3s ease;
      }
      .close:hover,
      .close:focus {
        color: #000000;
      }
      .modal h2 {
        font-family: 'Playfair Display', serif;
        margin-bottom: 20px;
        font-size: 1.8rem;
        color: #000000; 
        
        
      }
      .form-group {
        margin-bottom: 20px;
      }
      .form-group label {
        display: block;
        margin-bottom: 8px;
        color: #000000;
        font-weight: 600;
      }
      /* Estilos para campos de endereço preenchidos automaticamente */
      .form-group input[readonly] {
        background-color: #FFFFFF; /* Fundo um pouco mais claro para campos automáticos */
        border-style: dashed;
        cursor: default;
      }
      /* Estilos para agrupar campos de endereço */
      .address-section-title {
        font-family: 'Playfair Display', serif;
        color: #000000;
        font-size: 1.2rem;
        margin-top: 25px;
        margin-bottom: 15px;
        border-bottom: 2px solid #000000;
        padding-bottom: 5px;
      }
      /* Estilo para o campo CEP para indicar a funcionalidade */
      .cep-group {
        position: relative;
      }
      .cep-group label::after {
        content: ' (Auto-preenche o endereço)';
        font-size: 0.8rem;
        font-weight: 400;
        color: #000000;
      }
.form-group input,
		      .form-group textarea,
		      .form-group select {
		     /* Sombra para o texto do formulário */
        width: 100%;
        padding: 12px;
        border: 2px solid #000000;
        border-radius: 6px;
        font-family: 'Montserrat', sans-serif;
        font-size: 1rem;
        background-color: #FFFFFF; /* CORRIGIDO ERRO DE DIGITAÇÃO AQUI */
        color: #000000;
        transition: border-color 0.3s ease;
      }
      .form-group input:focus,
      .form-group textarea:focus,
      .form-group select:focus {
        outline: none;
        border-color: #000000;
      }
      .form-row {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 15px;
      }
      .form-group textarea {
        resize: vertical;
        min-height: 100px;
      }
      .btn-submit {
        background-color: #000000;
        color: #FFFFFF;
        width: 100%;
        padding: 14px;
        border: none;
        border-radius: 6px;
        font-weight: 700;
        font-size: 1rem;
        cursor: pointer;
        transition: all 0.3s ease;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
      }
      .btn-submit:hover {
        background-color: #000000;
        color: #FFFFFF;
        transform: scale(1.02);
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
      }
      .form-info {
        /* Fundo claro para caixa de informações do formulário */
        background-color: #FFFFFF;
        border-left: 4px solid #000000;
        padding: 15px;
        border-radius: 6px;
        margin-bottom: 20px;
        font-size: 0.9rem;
        color: #000000;
      }

      /* *** NOVO CSS PARA O MODAL DE CONTAGEM *** */
      .countdown-modal {
        display: none;
        position: fixed;
        z-index: 1001; /* Acima do modal de formulário */
        left: 0;
        top: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.6);
        animation: fadeIn 0.3s ease;
      }
      .countdown-modal-content {
        background-color: #FFFFFF;
        color: #000000;
        margin: 30% auto; /* Centraliza mais */
        padding: 30px;
        border-radius: 12px;
        width: 90%;
        max-width: 400px; /* Menor que o modal de formulário */
        box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6);
        text-align: center;
        animation: slideIn 0.3s ease;
      }
      .countdown-modal-content h3 {
        font-family: 'Playfair Display', serif;
        font-size: 1.6rem;
        color: #000000;
        margin-bottom: 15px;
      }
      .countdown-modal-content p {
        font-size: 1rem;
        line-height: 1.6;
        margin-bottom: 20px;
        color: #000000;
      }
      #countdown-timer {
        font-size: 1.8rem;
        font-weight: 700;
        color: #000000;
      }
      .btn-cancel {
        background-color: #FFFFFF;
        color: #000000;
        border: 2px solid #000000;
        padding: 10px 20px;
        border-radius: 6px;
        font-weight: 600;
        font-size: 0.9rem;
        cursor: pointer;
        transition: all 0.3s ease;
        margin-top: 15px;
      }
      .btn-cancel:hover {
        background-color: #000000;
        color: #FFFFFF;
      }
      /* *** FIM DO NOVO CSS *** */


      /* Footer section */
      footer {
        background-color: #FFFFFF;
        color: #000000;
        padding: 60px 20px 30px;
      }
      .footer-container {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        gap: 40px;
        max-width: 1200px;
        margin: 0 auto 40px;
      }
      .footer-col {
        flex: 1 1 250px;
      }
      .footer-col h3 {
        font-size: 1.2rem;
        margin-bottom: 15px;
        font-weight: 700;
        /* Cor sólida para melhor legibilidade no rodapé */
        color: #000000;
        background: none;
        -webkit-background-clip: initial;
        -webkit-text-fill-color: initial;
      }
      .footer-col p,
      .footer-col ul li {
        font-size: 0.9rem;
        margin-bottom: 10px;
        color: #000000;
        line-height: 1.8;
      }
      .footer-col a {
        color: #000000;
        text-decoration: none;
        transition: color 0.3s ease;
      }
      .footer-col a:hover {
        color: #000000;
      }
      .footer-col ul {
        list-style: none;
        padding: 0;
      }
      .social-icons {
        display: flex;
        gap: 15px;
        margin-top: 15px;
      }
      .social-icons a {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 40px;
        height: 40px;
        background-color: rgba(191, 170, 115, 0.1);
        border-radius: 50%;
        color: #000000;
        transition: all 0.3s ease;
      }
      .social-icons a:hover {
        background-color: #FFFFFF;
        color: #000000;
      }
      .copy {
        text-align: center;
        margin-top: 30px;
        padding-top: 30px;
        border-top: 1px solid #8F774A;
        font-size: 0.85rem;
        color: #000000;
      }

      /* Testimonials section */
      .testimonials {
        /* Fundo claro e alegre para depoimentos */
        background-color: #FFFFFF;
        padding: 60px 0;
      }
      .testimonials h2 {
        font-family: 'Playfair Display', serif;
        font-size: 2rem;
        margin-bottom: 30px;
        text-align: center;
        color: #000000; 
        
        
      }
      .testimonial-list {
        max-width: 800px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: 1fr;
        gap: 20px;
      }
      .testimonial-item {
        background-color: #FFFFFF;
        border-left: 4px solid #000000;
        padding: 20px;
        border-radius: 6px;
        color: #000000;
        font-style: italic;
      }

      /* Sticky CTA for mobile */
      .sticky-cta {
        display: none;
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        /* Utilize o mesmo gradiente metálico dourado do botão de personalização */
        background-color: #FFFFFF;
        color: #000000;
        text-align: center;
        padding: 15px;
        font-size: 1rem;
        z-index: 999;
      }
      .sticky-cta button {
        background: none;
        border: none;
        color: #000000;
        font-weight: 700;
        font-size: 1rem;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        cursor: pointer;
      }
      /* Garante que o ícone dentro do botão do CTA para mobile use a mesma cor do texto */
      .sticky-cta button i {
        color: inherit;
      }
      @media (max-width: 768px) {
        .sticky-cta { display: flex; justify-content: center; }
      }

      /* WhatsApp floating button - removido */
      /*
      .whatsapp-btn {
        position: fixed;
        bottom: 20px;
        right: 20px;
        width: 60px;
        height: 60px;
        background-color: #FFFFFF;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.8rem;
        color: #000000;
        text-decoration: none;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
        transition: all 0.3s ease;
        z-index: 999;
      }
      .whatsapp-btn:hover {
        transform: scale(1.1);
        box-shadow: 0 6px 16px rgba(191, 170, 115, 0.3);
      }
      */

      /* Oculta qualquer botão flutuante de WhatsApp que possa sobrar */
      .whatsapp-btn {
        display: none !important;
      }

      /* Responsive */
      @media (max-width: 768px) {
        .nav-bar h1 {
          font-size: 1.8rem;
        }
        .gallery .grid {
          grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
          gap: 20px;
        }
        .feature-grid {
          gap: 20px;
        }
        .feature-item {
          flex: 1 1 100%;
        }
        .trust-icons {
          gap: 20px;
        }
        .footer-container {
          gap: 20px;
        }
        .form-row {
          grid-template-columns: 1fr;
        }
        .modal-content {
        background-color: #FFFFFF;
        max-height: 90vh; /* Limita a altura do conteúdo do modal */
        overflow-y: auto; /* Permite a rolagem vertical do conteúdo */
          width: 95%;
          padding: 25px;
          margin: 20% auto;
        }
      }
    </style> 
  <style>
      /* Tornar o fundo e seções principais mais claros, sem alterar outras cores */
      body,
      .top-bar,
      .nav-bar,
      .slider,
      .about,
      .gallery,
      .information,
      .client-slider,
      .features,
      .trust-section,
      .testimonials,
      footer {
      background-color: #FFFFFF !important; /* CORRIGIDO ERRO DE DIGITAÇÃO AQUI */
      }
      /* Cartões e elementos em destaque têm um tom ligeiramente mais escuro para contraste */
.gallery .grid-item,
	      .results-slider-wrapper,
	      .feature-item,
	      .testimonial-item {
	        background-color: #FFFFFF !important; /* Fundo branco para os cards */
	      }
      /* A caixa de informações do formulário deve manter contraste, então use um tom um pouco mais claro */
.form-info {
	        background-color: #FFFFFF !important; /* Fundo branco para a caixa de informações do formulário */
	       color: #000000 !important;
	      }
      /* Modal de formulário mais claro */
.modal-content {
	        background-color: #FFFFFF !important; /* Fundo branco para o modal do formulário */
	      }
      /* Campos do formulário mais claros */
	      .form-group input,
	      .form-group textarea,
	      .form-group select {
	    background-color: #FFFFFF !important; /* CORRIGIDO ERRO DE DIGITAÇÃO AQUI */
	       color: #000000 !important; /* Cor do texto digitado: Preto */
	      }
	      /* Estilo para o placeholder (texto de exemplo) */
	      .form-group input::placeholder,
	      .form-group textarea::placeholder {
	        color: #555555 !important; /* Cor do placeholder: Cinza escuro */
	      }
    </style> 
  <script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', '831544759622621');
fbq('track', 'PageView');
</script> 
  <noscript>
    &lt;img height="1" width="1" style="display:none" src="https://www.facebook.com/tr?id=831544759622621&amp;amp;ev=PageView&amp;amp;noscript=1"&gt; 
  </noscript> 
 </head> 
 <body> 
  <header> 
   <div class="top-bar"> 
    <i class="fas fa-truck"></i> Frete grátis acima de R$ 359 | Parcelamento em até 3x sem juros 
   </div> 
   <nav class="nav-bar"> 
    <h1>Flor de véu</h1> 
    <div class="nav-icons"> 
     <a href="#" title="Buscar"><i class="fas fa-search"></i></a> 
     <a href="#" title="Minha conta"><i class="fas fa-user"></i></a> 
     <a href="#" title="Fale conosco" onclick="openFormModal(event)"> <i class="fas fa-comments"></i> </a> 
    </div> 
   </nav> 
  </header> 
  <section class="slider"> 
   <div class="slide-container"> 
    <div class="slide"> 
     <img src="https://i.ibb.co/q39WqJNF/IMG-20251101-WA0410.jpg" alt="Grinalda Artesanal 1"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/whCpv6CJ/IMG-20251101-WA0310.jpg" alt="Grinalda Artesanal 2"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/GQFH3CmW/IMG-20251101-WA0308.jpg" alt="Grinalda Artesanal 3"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/2r3bKG1/IMG-20251101-WA0325.jpg" alt="Grinalda Artesanal 4"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/yFyFWGDF/IMG-20251101-WA0303.jpg" alt="Grinalda Artesanal 5"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/yFcXGRZ7/IMG-20251101-WA0326.jpg" alt="Grinalda Artesanal 6"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/FLH9KXbw/IMG-20251101-WA0306.jpg" alt="Grinalda Artesanal 7"> 
    </div> 
    <div class="slide" style="display: none;"> 
     <img src="https://i.ibb.co/qLXXD4H6/IMG-20251101-WA0328.jpg" alt="Grinalda Artesanal 8"> 
    </div> 
   </div> 
   <button class="prev" onclick="changeSlide(-1)">❮</button> 
   <button class="next" onclick="changeSlide(1)">❯</button> 
  </section> 
  <section class="about"> 
   <div class="container"> 
    <h2>A História por Trás das Nossas Grinaldas</h2> 
    <div style="max-width: 800px; margin: 0 auto; line-height: 1.8; color: #555; font-size: 1rem;"> 
     <p style="margin-bottom: 20px;"> Tudo começou em 2023, com um simples sonho nosso: transformar amor em detalhes. </p> 
     <p style="margin-bottom: 20px;"> Começamos fazendo grinaldas em casa, com as próprias mãos, apenas para pessoas próximas. Mas cada peça saía tão cheia de emoção, tão delicada, que logo começaram a pedir mais… e mais. </p> 
     <p style="margin-bottom: 20px;"> Foi aí que percebemos que não eram só grinaldas — eram pedacinhos de sentimento, feitos com o coração, capazes de marcar momentos únicos. </p> 
     <p style="margin-bottom: 20px;"> Hoje, cada flor, cada brilho e cada laço continua sendo feito da mesma forma: com calma, carinho e a certeza de que, do outro lado, existe alguém esperando sentir aquele “é exatamente isso que eu queria”. </p> 
     <p style="margin-top: 30px; text-align: center; color: #000000; font-weight: 600; font-size: 1.1rem;"> 💫 A sua grinalda não é apenas um acessório — é parte da sua história. E é uma alegria nossa poder criar algo que fale por você, com o mesmo amor que nos une desde o primeiro dia. </p> 
    </div> 
   </div> 
  </section> 
  <section class="information welcome-section"> 
   <div class="container"> 
    <h2>Bem-vindo à Flor de Véu</h2> 
    <p> Cada grinalda é uma obra de arte artesanal, criada com paixão e dedicação para tornar seu dia especial ainda mais memorável. Utilizamos materiais de alta qualidade e técnicas refinadas para garantir que você se sinta como uma verdadeira noiva de contos de fadas. </p> 
   </div> 
  </section> 
  <section class="gallery"> 
   <div class="container"> 
    <h2>Nosso Portfólio</h2> 
    <p class="gallery-subtitle">Inspirações para sua grinalda personalizada - Cada peça é única e feita especialmente para você</p> 
    <div class="grid">
<div class="grid-item"> 
      <img src="https://i.ibb.co/4gDB8QNZ/br-11134103-81z1k-me7n0zbhidxcf5.webp" alt="Arranjo Folha de Luxo" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Folha de Luxo 
       </div> 
       <div class="product-price">
         A partir de R$ 259,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/7dDskBKn/br-11134103-7r98o-m8283s5vnms13d.webp" alt="Grinalda Arranjo Tiara Lateral Luxo" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Grinalda Arranjo Tiara Lateral Luxo 
       </div> 
       <div class="product-price">
         A partir de R$ 299,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/4wF2XcZc/br-11134207-81z1k-mh6xzxfbvuo0e4-resize-w1080-nl.webp" alt="Arranjo Grinalda Tiara Noiva" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Grinalda Tiara Noiva 
       </div> 
       <div class="product-price">
         A partir de R$ 234,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/Nk95Rtj/br-11134103-7r98o-m6s3yzble5v4a8.webp" alt="Acessórios Cabelo Luxo Noiva" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Acessórios Cabelo Luxo Noiva 
       </div> 
       <div class="product-price">
         A partir de R$ 399,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/pBgPhxQj/br-11134103-7r98o-lrhr5kwm5vsrab.webp" alt="Arranjo Cabelo 3 Folhas Pente" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Cabelo 3 Folhas Pente 
       </div> 
       <div class="product-price">
         A partir de R$ 244,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/5WBNkQt8/br-11134103-7r98o-m15essu8iann97.webp" alt="Orquídea Artesanal Tecido Siliconado" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Orquídea Artesanal Tecido Siliconado 
       </div> 
       <div class="product-price">
         A partir de R$ 344,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/8g1x9PN1/br-11134103-7r98o-mcnpn7hr2r0280.webp" alt="Pente Artesanal Flor Metálica" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Pente Artesanal Flor Metálica 
       </div> 
       <div class="product-price">
         A partir de R$ 254,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/Nds0h7bh/br-11134103-81z1k-mes2b729xjwg1e.webp" alt="Arranjo Tiara Grinalda Noiva Luxo" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Tiara Grinalda Noiva Luxo 
       </div> 
       <div class="product-price">
         A partir de R$ 477,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/s9DpnsRr/br-11134103-7r98o-lvaoorwtx52026.webp" alt="Arranjo Grinalda Tiara Floral Branca" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Grinalda Tiara Floral Branca 
       </div> 
       <div class="product-price">
         A partir de R$ 429,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/9DdWyFH/br-11134103-7r98o-mc96rlbw5bzf0e.webp" alt="Tiara Elegante Noivas e Debutantes" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Tiara Elegante Noivas e Debutantes 
       </div> 
       <div class="product-price">
         A partir de R$ 254,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/s9DpnsRr/br-11134103-7r98o-lvaoorwtx52026.webp" alt="Arranjo Grinalda Tiara Floral Branca" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Grinalda Tiara Floral Branca 
       </div> 
       <div class="product-price">
         A partir de R$ 429,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
<div class="grid-item"> 
      <img src="https://i.ibb.co/4wF2XcZc/br-11134207-81z1k-mh6xzxfbvuo0e4-resize-w1080-nl.webp" alt="Arranjo Grinalda Tiara Noiva" style="height: 320px; width: 100%; object-fit: cover;"> 
      <div class="product-info"> 
       <div class="product-name">
         Arranjo Grinalda Tiara Noiva 
       </div> 
       <div class="product-price">
         A partir de R$ 234,90 
       </div> 
       <div class="rating" style="color: #d4a574; margin-bottom: 8px; font-size: 0.9rem;"> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
        <i class="fas fa-star"></i> 
       </div> 
       <div class="product-installment">
         Personalização e parcelamento em até 3x sem juros 
       </div> 
       <div class="product-actions"> 
        <button class="btn-personalize" onclick="startLeadCountdown(this, event)"> <i class="fab fa-whatsapp"></i> Personalizar Agora </button> 
       </div> 
      </div>
    </div> 
   </div> 
  </section> 
  <section class="information"> 
   <div class="container"> 
    <h2>Por que escolher a Flor de Véu?</h2> 
    <h3>Qualidade Premium</h3> 
    <p> Todas as nossas grinaldas são confeccionadas com materiais de primeira qualidade, incluindo, cristais e pérolas autênticas. Cada peça é inspecionada rigorosamente antes de ser enviada. </p> 
    <h3>Personalização Total</h3> 
    <p> Todas as nossas grinaldas são confeccionadas com materiais de primeira qualidade incluindo as flores modeladas à mão, utilizamos cristais de vidro, pérolas sintéticas e naturais. Cada peça é inspecionada rigorosamente antes de ser enviada. </p> 
    <h3>Entrega Rápida e Segura</h3> 
    <ul> 
     <li>Frete grátis para compras acima de R$ 359</li> 
     <li>Entrega em até 7 dias úteis</li> 
     <li>Embalagem especial com cuidado extra</li> 
     <li>Rastreamento de pedido em tempo real</li> 
    </ul> 
    <h3>Garantia de Satisfação</h3> 
    <p> Se você não estiver completamente satisfeita com sua grinalda, oferecemos 30 dias de garantia de devolução. Sua satisfação é nossa prioridade! </p> 
    <h3>Prazos de Confecção e Entrega</h3> 
    <ul> 
     <li><strong>Prazo de Confecção:</strong> 8 dias</li> 
     <li><strong>Prazo de Envio:</strong> 7 dias úteis</li> 
     <li><strong>Atendimento:</strong> Os pedidos são atendidos por ordem de chegada e pagamento</li> 
     <li><strong>Antecedência Recomendada:</strong> Mínimo de 30 dias de antecedência para que sua encomenda seja feita atenciosamente com muito capricho</li> 
    </ul> 
   </div> 
  </section> 
  <iframe height="0" width="0" style="display: none; visibility: hidden;"></iframe> 
  <section class="features"> 
   <section class="client-slider"> 
    <div class="container"> 
     <h2>Nossas Noivas - Resultados Reais</h2> 
     <div class="results-slider-wrapper"> 
      <div class="results-slide-container" id="resultsSlideContainer"> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/4w6Yjc6w/IMG-20251101-WA0405.jpg" alt="Resultado 1"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/3yr7nXc4/IMG-20251101-WA0404.jpg" alt="Resultado 2"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/Q74KpHb8/IMG-20251101-WA0406.jpg" alt="Resultado 3"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/hRZyJwT4/IMG-20251101-WA0407.jpg" alt="Resultado 4"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/3ymsbKT7/IMG-20251101-WA0409.jpg" alt="Resultado 5"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/V0npwGRB/IMG-20251101-WA0408.jpg" alt="Resultado 6"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/q39WqJNF/IMG-20251101-WA0410.jpg" alt="Resultado 7"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/8D2Xfmwr/IMG-20251101-WA0403.jpg" alt="Resultado 8"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/G3tqD2hj/IMG-20251101-WA0402.jpg" alt="Resultado 9"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/bgFq02Xd/IMG-20251101-WA0400.jpg" alt="Resultado 10"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/C3Wg0ZBq/IMG-20251101-WA0401.jpg" alt="Resultado 11"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/YHLYk45/IMG-20251101-WA0398.jpg" alt="Resultado 12"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/NndMhThn/IMG-20251101-WA0331.jpg" alt="Resultado 13"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/svZV8qFw/IMG-20251101-WA0330.jpg" alt="Resultado 14"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/PzsGRZ79/IMG-20251101-WA0329.jpg" alt="Resultado 15"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/qLXXD4H6/IMG-20251101-WA0328.jpg" alt="Resultado 16"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/yFcXGRZ7/IMG-20251101-WA0326.jpg" alt="Resultado 17"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/2r3bKG1/IMG-20251101-WA0325.jpg" alt="Resultado 18"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/yBK5NW15/IMG-20251101-WA0322.jpg" alt="Resultado 19"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/Gvj5zyLr/IMG-20251101-WA0321.jpg" alt="Resultado 20"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/rKvbz00V/IMG-20251101-WA0319.jpg" alt="Resultado 21"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/35Ny56CG/IMG-20251101-WA0317.jpg" alt="Resultado 22"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/3nbpSKJ/IMG-20251101-WA0316.jpg" alt="Resultado 23"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/GQ5bXMj5/IMG-20251101-WA0314.jpg" alt="Resultado 24"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/NnbN5ndK/IMG-20251101-WA0312.jpg" alt="Resultado 25"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/whCpv6CJ/IMG-20251101-WA0310.jpg" alt="Resultado 26"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/x8CYRz9x/IMG-20251101-WA0309.jpg" alt="Resultado 27"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/GQFH3CmW/IMG-20251101-WA0308.jpg" alt="Resultado 28"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/C30ZTZty/IMG-20251101-WA0307.jpg" alt="Resultado 29"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/FLH9KXbw/IMG-20251101-WA0306.jpg" alt="Resultado 30"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/21GmjLVr/IMG-20251101-WA0305.jpg" alt="Resultado 31"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/50Gnj6m/IMG-20251101-WA0304.jpg" alt="Resultado 32"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/yFyFWGDF/IMG-20251101-WA0303.jpg" alt="Resultado 33"> 
       </div> 
       <div class="results-slide"> 
        <img src="https://i.ibb.co/tpntvxpp/IMG-20251030-WA0107.jpg" alt="Resultado 34"> 
       </div> 
      </div> 
      <button class="results-prev" onclick="changeResultsSlide(-1)">❮</button> 
      <button class="results-next" onclick="changeResultsSlide(1)">❯</button> 
     </div> 
    </div> 
   </section> 
   <section class="information"> 
    <div class="container"> 
     <h2>Diferenciais da Flor de Véu</h2> 
     <div class="feature-grid"> 
      <div class="feature-item"> 
       <div class="feature-icon"> 
        <i class="fas fa-hand-holding-heart"></i> 
       </div> 
       <h3>100% Artesanal</h3> 
       <p>Cada grinalda é feita à mão com cuidado e atenção aos detalhes para garantir qualidade única.</p> 
      </div> 
      <div class="feature-item"> 
       <div class="feature-icon"> 
        <i class="fas fa-star"></i> 
       </div> 
       <h3>Materiais Premium</h3> 
       <p>Utilizamos apenas materiais de primeira qualidade para criar peças que duram e impressionam.</p> 
      </div> 
      <div class="feature-item"> 
       <div class="feature-icon"> 
        <i class="fas fa-palette"></i> 
       </div> 
       <h3>Personalização Total</h3> 
       <p>Customize sua grinalda com as cores e detalhes que melhor combinam com seu estilo pessoal.</p> 
      </div> 
      <div class="feature-item"> 
       <div class="feature-icon"> 
        <i class="fas fa-shipping-fast"></i> 
       </div> 
       <h3>Entrega Rápida</h3> 
       <p>Frete grátis acima de R$ 359 e entrega em até 7 dias úteis para todo Brasil.</p> 
      </div> 
     </div> 
    </div> 
   </section> 
   <section class="trust-section"> 
    <div class="container"> 
     <div class="trust-icons"> 
      <div class="trust-item"> 
       <div class="trust-icon"> 
        <i class="fas fa-lock"></i> 
       </div> 
       <div class="trust-text">
         Compra Segura 
       </div> 
      </div> 
      <div class="trust-item"> 
       <div class="trust-icon"> 
        <i class="fas fa-undo"></i> 
       </div> 
       <div class="trust-text">
         30 Dias de Garantia 
       </div> 
      </div> 
      <div class="trust-item"> 
       <div class="trust-icon"> 
        <i class="fas fa-credit-card"></i> 
       </div> 
       <div class="trust-text">
         Parcelamento em 3x 
       </div> 
      </div> 
      <div class="trust-item"> 
       <div class="trust-icon"> 
        <i class="fas fa-headset"></i> 
       </div> 
       <div class="trust-text">
         Suporte 24/7 
       </div> 
      </div> 
     </div> 
    </div> 
   </section> 
   <section class="testimonials"> 
    <div class="container"> 
     <h2>Depoimentos de Noivas Reais</h2> 
     <div class="testimonial-list"> 
      <div class="testimonial-item"> 
       <p>"Minha grinalda ficou exatamente como sonhei! A atenção aos detalhes é incrível." – Ana P.</p> 
      </div> 
      <div class="testimonial-item"> 
       <p>"Recebi tantos elogios! Materiais de alta qualidade e atendimento impecável." – Mariana S.</p> 
      </div> 
      <div class="testimonial-item"> 
       <p>"Super recomendo! Entrega rápida e produto maravilhoso." – Juliana R.</p> 
      </div> 
     </div> 
    </div> 
   </section> 
   <section class="cta"> 
    <div class="container"> 
     <h2>Pronta para brilhar no seu grande dia?</h2> 
     <p> Personalize sua grinalda perfeita agora mesmo e garanta o acessório que vai eternizar o seu dia. Complete o formulário e fale com a nossa equipe para criar uma peça exclusiva para você! </p> 
     <button class="btn" onclick="openFormModal(event)" style="color: #000000;  color: #000000; padding: 15px 40px; border-radius: 6px; font-weight: 700; text-decoration: none; transition: all 0.3s ease; font-size: 1rem; border: none; cursor: pointer;"> <i class="fab fa-whatsapp"></i> Fale Conosco Agora </button> 
    </div> 
   </section> 
   <footer> 
    <div class="container footer-container"> 
     <div class="footer-col"> 
      <h3>Flor de véu</h3> 
      <p> Grinaldas artesanais personalizadas. Cada peça é única, feita com amor e dedicação para o seu dia especial. </p> 
      <div class="social-icons"> 
       <a href="#" title="Instagram"><i class="fab fa-instagram"></i></a> 
       <a href="#" title="Facebook"><i class="fab fa-facebook-f"></i></a> 
       <a href="#" title="Pinterest"><i class="fab fa-pinterest-p"></i></a> 
      </div> 
     </div> 
     <div class="footer-col"> 
      <h3>Informações Legais</h3> 
      <ul> 
       <li><a href="#" onclick="openTermosModal(event)">Termos de Uso</a></li> 
       <li><a href="#" onclick="openPrivacidadeModal(event)">Política de Privacidade</a></li> 
       <li><a href="#gallery">Portfólio</a></li> 
       <li><a href="#" onclick="openFormModal(event)">Fale Conosco</a></li> 
      </ul> 
     </div> 
     <div class="footer-col"> 
      <h3>Dados de Contato</h3> 
      <p style="display: flex; align-items: center; gap: 8px;"> <i class="fab fa-whatsapp" style="color: #000000;"></i> <a href="https://wa.me/557183346651" target="_blank" rel="noopener">(71) 8334-6651</a> </p> 
     </div> 
     <div class="footer-col"> 
      <h3>Links Úteis</h3> 
      <ul> 
       <li><a href="#about">Sobre Nós</a></li> 
       <li><a href="#client-slider">Resultados</a></li> 
       <li><a href="#">Trocas e Devoluções</a></li> 
       <li><a href="#">Formas de Pagamento</a></li> 
      </ul> 
     </div> 
    </div> 
    <div class="copy"> 
     <p>© 2025 Flor de Véu - Grinaldas Artesanais Personalizadas. Todos os direitos reservados.</p> 
    </div> 
   </footer> 
   <div id="formModal" class="modal"> 
    <div class="modal-content"> 
     <span class="close" onclick="closeFormModal()">×</span> 
     <h2><i class="fab fa-whatsapp"></i> Personalize sua Grinalda</h2> 
     <div class="form-info"> 
      <strong>Como funciona:</strong> Preencha o formulário abaixo e enviaremos seus dados para o WhatsApp. Assim você poderá conversar conosco sobre sua grinalda personalizada! 
     </div> 
     <form id="personalizationForm" action="https://formsubmit.co/grinaldasflordeveu@gmail.com" method="POST" onsubmit="handleSubmit(event)"> 
      <div class="form-group"> 
       <label for="name">Nome *</label> 
       <input type="text" id="name" name="name" placeholder="Seu primeiro nome" required> 
      </div> 
      <div class="form-group"> 
       <label for="sobrenome">Sobrenome *</label> 
       <input type="text" id="sobrenome" name="sobrenome" placeholder="Seu sobrenome" required> 
      </div> 
      <div class="form-group"> 
       <label for="email">Email *</label> 
       <input type="email" id="email" name="email" placeholder="seu.email@exemplo.com" required> 
      </div> 
      <div class="form-group"> 
       <label for="phone">Telefone (WhatsApp) *</label> 
       <input type="tel" id="phone" name="phone" placeholder="(XX) XXXXX-XXXX" required> 
      </div> 
      <div class="form-group"> 
       <label for="estado">Estado *</label> 
       <input type="text" id="estado" name="estado" placeholder="Ex: SP, RJ, BA" required> 
      </div> 
      <div class="form-group"> 
       <label for="descricao">Descreva a personalização da sua grinalda</label> 
       <textarea id="descricao" name="descricao" placeholder="Exemplo: Quero uma grinalda com flores de porcelana fria, na cor off-white, com detalhes em pérolas e cristais. O estilo deve ser mais delicado e romântico, com cerca de 20cm de comprimento." required></textarea> 
      </div>
      <input type="hidden" name="_next" value="https://wa.link/hwahcv"> 
      <input type="hidden" name="_captcha" value="false"> 
      <button type="submit" class="btn-submit"> <i class="fab fa-whatsapp"></i> Enviar para WhatsApp </button> 
     </form> 
    </div> 
   </div> 
   <div id="termosModal" class="modal"> 
    <div class="modal-content"> 
     <span class="close" onclick="closeTermosModal()">×</span> 
     <h2>Termos de Uso</h2> 
     <p>Ao realizar um pedido nesta página, você concorda em ser contatado pelo nosso time via WhatsApp para confirmar os dados da compra e entrega. Preços, prazos de entrega e condições de pagamento podem variar conforme a região. Os resultados do uso do produto podem variar de pessoa para pessoa. Garantimos o direito de devolução em até 7 dias após o recebimento, conforme o Código de Defesa do Consumidor.</p> 
    </div> 
   </div> 
   <div id="privacidadeModal" class="modal"> 
    <div class="modal-content"> 
     <span class="close" onclick="closePrivacidadeModal()">×</span> 
     <h2>Política de Privacidade</h2> 
     <p>Seus dados pessoais (como nome, WhatsApp e endereço) são coletados apenas para processar seu pedido e manter contato sobre sua compra. Não compartilhamos, vendemos ou cedemos suas informações para terceiros. Você pode solicitar a exclusão dos seus dados a qualquer momento entrando em contato pelo nosso canal de atendimento.</p> 
    </div> 
   </div> 
   <div id="countdownModal" class="countdown-modal"> 
    <div class="countdown-modal-content"> 
     <h3><i class="fab fa-whatsapp" style="color: #25D366;"></i> Quase lá!</h3> 
     <p>Você está sendo redirecionado para o WhatsApp para falar com nossa especialista.</p> 
     <p>Isso acontecerá em <span id="countdown-timer">10</span> segundos...</p> 
     <button class="btn-cancel" onclick="cancelLeadCountdown()">Cancelar</button> 
    </div> 
   </div> 
   <script>      let currentSlide = 0;
      let currentClientSlide = 0;
      let currentResultsSlide = 0;
      let resultsAutoSlideInterval;
      let heroAutoSlideInterval;

      function changeSlide(n) {
        const slides = document.querySelectorAll('.slide');
        currentSlide += n;
        if (currentSlide >= slides.length) currentSlide = 0;
        if (currentSlide < 0) currentSlide = slides.length - 1;
        
        slides.forEach(slide => slide.style.display = 'none');
        slides[currentSlide].style.display = 'flex';
        
        resetHeroAutoSlide();
      }

      function autoSlideHero() {
        changeSlide(1);
      }

      function resetHeroAutoSlide() {
        clearInterval(heroAutoSlideInterval);
        heroAutoSlideInterval = setInterval(autoSlideHero, 4000);
      }

      function changeClientSlide(n) {
        const slides = document.querySelectorAll('.client-slide');
        currentClientSlide += n;
        if (currentClientSlide >= slides.length) currentClientSlide = 0;
        if (currentClientSlide < 0) currentClientSlide = slides.length - 1;
        
        slides.forEach(slide => slide.style.display = 'none');
        slides[currentClientSlide].style.display = 'flex';
      }

      function changeResultsSlide(n) {
        const container = document.getElementById('resultsSlideContainer');
        const slides = document.querySelectorAll('.results-slide');
        currentResultsSlide += n;
        
        if (currentResultsSlide >= slides.length) currentResultsSlide = 0;
        if (currentResultsSlide < 0) currentResultsSlide = slides.length - 1;
        
        const offset = -currentResultsSlide * 100;
        container.style.transform = 'translateX(' + offset + '%)';
        
        resetResultsAutoSlide();
      }

      function autoSlideResults() {
        changeResultsSlide(1);
      }

      function resetResultsAutoSlide() {
        clearInterval(resultsAutoSlideInterval);
        resultsAutoSlideInterval = setInterval(autoSlideResults, 4000);
      }

      window.addEventListener('load', function() {
        resultsAutoSlideInterval = setInterval(autoSlideResults, 4000);
        heroAutoSlideInterval = setInterval(autoSlideHero, 4000);
      });

      // Modal functions
	      function openFormModal(event) {
	        if (event) event.preventDefault();
	        document.getElementById('formModal').style.display = 'block';
	      }

	      function closeFormModal() {
	        document.getElementById('formModal').style.display = 'none';
	      }

	      function openTermosModal(event) {
	        if (event) event.preventDefault();
	        document.getElementById('termosModal').style.display = 'block';
	      }

	      function closeTermosModal() {
	        document.getElementById('termosModal').style.display = 'none';
	      }

	      function openPrivacidadeModal(event) {
	        if (event) event.preventDefault();
	        document.getElementById('privacidadeModal').style.display = 'block';
	      }

	      function closePrivacidadeModal() {
	        document.getElementById('privacidadeModal').style.display = 'none';
	      }

	      window.onclick = function(event) {
	        const formModal = document.getElementById('formModal');
	        const termosModal = document.getElementById('termosModal');
	        const privacidadeModal = document.getElementById('privacidadeModal');

	        if (event.target == formModal) {
	          formModal.style.display = 'none';
	        }
	        if (event.target == termosModal) {
	          termosModal.style.display = 'none';
	        }
	        if (event.target == privacidadeModal) {
	          privacidadeModal.style.display = 'none';
	        }
	      }




    </script> 
   <script>
// --- VARIÁVEIS GLOBAIS ---
let lastViewedProduct = null;
let lastInitiatedCheckout = null;

// *** NOVAS VARIÁVEIS PARA A CONTAGEM REGRESSIVA ***
let countdownInterval = null; // Armazena o timer
let currentCountdownProduct = null; // Armazena os dados do produto durante a contagem
const COUNTDOWN_SECONDS = 10; // *** ALTERADO PARA 10 SEGUNDOS CONFORME SUA SOLICITAÇÃO ***


// --- FUNÇÕES DO PIXEL E PRODUTO ---

// Função para extrair dados do produto (sem alterações)
function getProductData(element) {
    const item = element.closest('.grid-item');
    if (!item) return null;

    const name = item.querySelector('.product-name').textContent.trim();
    const priceText = item.querySelector('.product-price')?.textContent || '';
    const priceMatch = priceText.match(/(\d+[\.,]?\d*)/);
    const price = priceMatch ? parseFloat(priceMatch[1].replace(/\./g, '').replace(',', '.')) : 0.0;
    const id = item.getAttribute('data-product-id') || name.replace(/\s/g, '-').toLowerCase();

    return {
        content_id: id,
        content_name: name,
        value: price,
        currency: 'BRL',
        content_type: 'product',
        content_category: 'Grinaldas Artesanais'
    };
}


// --- FUNÇÕES DO NOVO FLUXO DE CONTAGEM REGRESSIVA ---

/**
 * PASSO 1: Inicia a contagem regressiva
 * Chamado pelo 'onclick' dos botões "Personalizar Agora".
 */
function startLeadCountdown(button, event) {
    if (event) event.preventDefault();

    // 1. Pega os dados do produto e armazena globalmente
    currentCountdownProduct = getProductData(button);
    if (!currentCountdownProduct) {
        console.error("Não foi possível encontrar os dados do produto.");
        return;
    }

    // 2. Reseta o timer e exibe o modal de contagem
    document.getElementById('countdown-timer').innerText = COUNTDOWN_SECONDS;
    document.getElementById('countdownModal').style.display = 'block';

    // 3. Limpa qualquer timer anterior e inicia um novo
    clearInterval(countdownInterval);
    countdownInterval = setInterval(updateCountdown, 1000); // 1000ms = 1 segundo
}

/**
 * PASSO 2: Atualiza o timer a cada segundo
 * Chamado pelo 'setInterval'
 */
function updateCountdown() {
    const timerEl = document.getElementById('countdown-timer');
    let seconds = parseInt(timerEl.innerText, 10);
    seconds--;
    timerEl.innerText = seconds;

    // 3. Quando o timer chega a 0, dispara o Lead e redireciona
    if (seconds <= 0) {
        clearInterval(countdownInterval);
        fireConfirmedLead();
    }
}

/**
 * PASSO 3 (SUCESSO): Dispara o Lead e Redireciona
 * Chamado quando a contagem chega a 0.
 */
function fireConfirmedLead() {
    // 1. Esconde o modal
    document.getElementById('countdownModal').style.display = 'none';

    // 2. Verifica se temos um produto armazenado
    if (!currentCountdownProduct) {
        console.error("Lead confirmado, mas dados do produto foram perdidos.");
        return;
    }

    // 3. **DISPARA O PIXEL DE LEAD QUALIFICADO (com valor)**
    fbq('track', 'Lead', {
        content_name: currentCountdownProduct.content_name,
        content_category: currentCountdownProduct.content_category,
        content_ids: [currentCountdownProduct.content_id],
        content_type: currentCountdownProduct.content_type,
        value: currentCountdownProduct.value,
        currency: currentCountdownProduct.currency,
        num_items: 1
    });
    console.log('FBQ Event: Lead QUALIFICADO (pós-contagem)', currentCountdownProduct.content_name);

    // 4. Monta a mensagem e redireciona para o WhatsApp
    const whatsappNumber = '557183346651';
    const valorFormatado = currentCountdownProduct.value.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    const mensagem = `Olá! Tenho interesse na ${currentCountdownProduct.content_name} (a partir de ${valorFormatado}) e gostaria de personalizar a minha.`;
    
    const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(mensagem)}`;
    window.open(whatsappUrl, '_blank');

    // 5. Limpa a variável global
    currentCountdownProduct = null;
}

/**
 * PASSO 3 (CANCELAR): O usuário clicou em "Cancelar"
 * Chamado pelo 'onclick' do botão "Cancelar".
 */
function cancelLeadCountdown() {
    // 1. Para o timer
    clearInterval(countdownInterval);

    // 2. Esconde o modal
    document.getElementById('countdownModal').style.display = 'none';

    // 3. Limpa os dados do produto (NENHUM PIXEL É DISPARADO)
    console.log('Lead cancelado pelo usuário.');
    currentCountdownProduct = null;
}


// --- FUNÇÕES DO FORMULÁRIO GENÉRICO (Fale Conosco) ---

// Esta função antiga (handlePersonalizeClick) não é mais usada pelos botões de produto,
// mas a mantemos caso você queira usá-la para disparar o 'InitiateCheckout' em outro lugar.
// Por enquanto, ela não é chamada.
function handlePersonalizeClick(button, event) {
    if (event) event.preventDefault();
    const product = getProductData(button);
    if (product) {
        lastInitiatedCheckout = product;
        fbq('track', 'InitiateCheckout', {
            content_name: product.content_name,
            content_category: product.content_category,
            content_ids: [product.content_id],
            content_type: product.content_type,
            value: product.value,
            currency: product.currency,
            num_items: 1
        });
        console.log('FBQ Event: InitiateCheckout', product.content_name);
    }
    openFormModal(event);
}


// 3. Lead - disparado ao enviar o formulário (do "Fale Conosco" genérico)
// (Sem alterações, continua funcionando para o "Fale Conosco")
function handleSubmit(event) {
    event.preventDefault();
        // Captura os dados do formulário
        const form = event.target;
        const name = form.querySelector('[name="name"]').value;
        const sobrenome = form.querySelector('[name="sobrenome"]').value;
        const email = form.querySelector('[name="email"]').value;
        const phone = form.querySelector('[name="phone"]').value;
        const estado = form.querySelector('[name="estado"]').value;
        const descricao = form.querySelector('[name="descricao"]').value;
    
        // Monta a mensagem para o WhatsApp com os dados preenchidos
        const mensagem = `Olá! Gostaria de personalizar minha grinalda.

*Dados do Cliente:*
Nome: ${name} ${sobrenome}
Email: ${email}
Telefone: ${phone}
Estado: ${estado}

*Descrição da Grinalda:*
${descricao}`;

    // Dispara o evento de Lead (Cliente Potencial)
    if (lastInitiatedCheckout) {
        fbq('track', 'Lead', {
            content_name: lastInitiatedCheckout.content_name,
            content_category: lastInitiatedCheckout.content_category,
            content_ids: [lastInitiatedCheckout.content_id],
            content_type: lastInitiatedCheckout.content_type,
            value: lastInitiatedCheckout.value,
            currency: lastInitiatedCheckout.currency,
            num_items: 1
        });
        console.log('FBQ Event: Lead (from product form)', lastInitiatedCheckout.content_name);
    } else {
        fbq('track', 'Lead', {
            content_name: 'Contato Genérico via Formulário',
            content_category: 'Grinaldas Artesanais',
            content_type: 'lead'
        });
        console.log('FBQ Event: Lead (Generic Form)');
    }

    // Abre o WhatsApp com a mensagem preenchida
    const whatsappUrl = 'https://wa.me/557183346651?text=' + encodeURIComponent(mensagem);
    window.open(whatsappUrl, '_blank');

        // Fecha o modal e limpa o formulário
        closeFormModal();
        form.reset();
    }
    
    // Adicionar formatação de telefone
    document.getElementById('phone')?.addEventListener('input', function(e) {
        let value = e.target.value.replace(/\D/g, '');
        if (value.length > 0) {
            value = '(' + value.slice(0, 2) + ') ' + value.slice(2, 7) + '-' + value.slice(7, 11);
        }
        e.target.value = value;
    });
</script> 
  </section> 
  <!-- Google tag (gtag.js) --> 
  <iframe height="0" width="0" style="display: none; visibility: hidden;"></iframe>
  <iframe height="0" width="0" style="display: none; visibility: hidden;"></iframe> 
 </body>
</html>
