<!doctype html>
<html lang="pt-BR" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chá Rifa da Lunna</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&amp;family=Quicksand:wght@300;400;500;600&amp;display=swap" rel="stylesheet">
  <style>
    :root {
      --color-bg: #FFF5F7;
      --color-surface: #FFFFFF;
      --color-text: #4A3728;
      --color-primary: #E8A4B8;
      --color-secondary: #B8D4E8;
    }
    
    * {
      box-sizing: border-box;
    }
    
    .font-display {
      font-family: 'Playfair Display', serif;
    }
    
    .font-body {
      font-family: 'Quicksand', sans-serif;
    }
    
    .number-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(45px, 1fr));
      gap: 6px;
    }
    
    @media (min-width: 640px) {
      .number-grid {
        grid-template-columns: repeat(10, 1fr);
      }
    }
    
    .number-btn {
      aspect-ratio: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.75rem;
      cursor: pointer;
      transition: all 0.2s ease;
      border: 2px solid transparent;
    }
    
    .number-btn.available {
      background: var(--color-surface);
      color: var(--color-text);
      border-color: var(--color-primary);
    }
    
    .number-btn.available:hover {
      background: var(--color-primary);
      color: white;
      transform: scale(1.05);
    }
    
    .number-btn.sold {
      background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
      color: white;
      cursor: not-allowed;
      opacity: 0.8;
    }
    
    .number-btn.selected {
      background: var(--color-primary);
      color: white;
      border-color: var(--color-text);
      transform: scale(1.1);
      box-shadow: 0 4px 15px rgba(232, 164, 184, 0.4);
    }
    
    .modal-overlay {
      background: rgba(74, 55, 40, 0.5);
      backdrop-filter: blur(4px);
    }
    
    .toast {
      animation: slideIn 0.3s ease, fadeOut 0.3s ease 2.7s forwards;
    }
    
    @keyframes slideIn {
      from { transform: translateY(-100%); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    
    @keyframes fadeOut {
      to { opacity: 0; transform: translateY(-20px); }
    }
    
    .stork-icon {
      animation: float 3s ease-in-out infinite;
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    .sparkle {
      position: absolute;
      width: 4px;
      height: 4px;
      background: var(--color-primary);
      border-radius: 50%;
      animation: sparkle 2s ease-in-out infinite;
    }
    
    @keyframes sparkle {
      0%, 100% { opacity: 0; transform: scale(0); }
      50% { opacity: 1; transform: scale(1); }
    }
    
    .preloader {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: linear-gradient(135deg, #FFF5F7 0%, #F0E5FF 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      flex-direction: column;
      gap: 2rem;
    }
    
    .preloader.hidden {
      display: none;
    }
    
    .preloader-content {
      text-align: center;
    }
    
    .baby-girl {
      font-size: 5rem;
      animation: wave 0.6s ease-in-out infinite;
      display: inline-block;
    }
    
    @keyframes wave {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(-15deg); }
      75% { transform: rotate(15deg); }
    }
    
    .floating-items {
      width: 200px;
      height: 80px;
      position: relative;
      margin: 0 auto;
    }
    
    .floating-item {
      position: absolute;
      font-size: 2.5rem;
      animation: float-around 3s ease-in-out infinite;
    }
    
    .bottle {
      animation-delay: 0s;
      left: 0;
    }
    
    .teddy {
      animation-delay: 0.3s;
      left: 50%;
      transform: translateX(-50%);
    }
    
    .pacifier {
      animation-delay: 0.6s;
      right: 0;
    }
    
    @keyframes float-around {
      0% {
        transform: translateX(0) translateY(0) scale(1);
        opacity: 0.6;
      }
      25% {
        transform: translateX(20px) translateY(-20px) scale(1.1);
        opacity: 1;
      }
      50% {
        transform: translateX(0) translateY(-40px) scale(1);
        opacity: 0.8;
      }
      75% {
        transform: translateX(-20px) translateY(-20px) scale(1.1);
        opacity: 1;
      }
      100% {
        transform: translateX(0) translateY(0) scale(1);
        opacity: 0.6;
      }
    }
    
    .preloader-text {
      font-family: 'Quicksand', sans-serif;
      color: var(--color-text);
      font-size: 1.25rem;
      font-weight: 500;
    }
    
    .dots {
      display: inline-block;
      animation: dots 1.5s steps(4, end) infinite;
    }
    
    @keyframes dots {
      0%, 20% { content: ''; }
      40% { content: '.'; }
      60% { content: '..'; }
      80%, 100% { content: '...'; }
    }
    
    .welcome-text {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem;
      color: var(--color-primary);
      font-weight: 600;
      animation: fadeInScale 1s ease-out;
      opacity: 1;
    }
    
    @keyframes fadeInScale {
      from {
        opacity: 0;
        transform: scale(0.5);
      }
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js" type="text/javascript"></script>
 </head>
 <body class="h-full font-body" style="background: var(--color-bg); color: var(--color-text);">
  <!-- Preloader com menina bebê e objetos flutuantes -->
  <div id="preloader" class="preloader">
   <div class="preloader-content">
    <div class="floating-items">
     <div class="floating-item bottle">
      🍼
     </div>
     <div class="floating-item teddy">
      🧸
     </div>
     <div class="floating-item pacifier">
      🎀
     </div>
    </div>
    <div class="baby-girl">
     👧
    </div>
    <p class="welcome-text">Seja bem vindo! 💕</p>
    <p class="preloader-text">Carregando<span class="dots">...</span></p>
   </div>
  </div>
  <div id="app" class="h-full w-full overflow-auto"><!-- Header -->
   <header class="relative overflow-hidden py-8 px-4 text-center" style="background: linear-gradient(180deg, var(--color-primary) 0%, var(--color-bg) 100%);">
    <div class="sparkle" style="top: 20%; left: 10%; animation-delay: 0s;"></div>
    <div class="sparkle" style="top: 30%; left: 85%; animation-delay: 0.5s;"></div>
    <div class="sparkle" style="top: 60%; left: 15%; animation-delay: 1s;"></div>
    <div class="sparkle" style="top: 50%; left: 90%; animation-delay: 1.5s;"></div><!-- Stork Icon -->
    <div class="stork-icon text-6xl mb-4">
     🎀
    </div>
    <h1 id="main-title" class="font-display text-4xl md:text-5xl font-bold mb-2" style="color: var(--color-text);">Chá Rifa da Lunna</h1>
    <p id="welcome-text" class="text-lg md:text-xl opacity-80 max-w-md mx-auto mb-4">Ajude a preparar o quartinho da nossa princesinha! 💕</p>
    <div class="flex flex-wrap justify-center gap-4 text-sm">
     <div class="px-4 py-2 rounded-full" style="background: var(--color-surface);">
      📅 <span id="event-date-display">15 de Março de 2025</span>
     </div>
     <div class="px-4 py-2 rounded-full" style="background: var(--color-surface);">
      🎫 <span id="ticket-price-display">R$ 20,00</span> por número
     </div>
    </div>
   </header><!-- Stats Bar -->
   <div class="py-4 px-4" style="background: var(--color-surface);">
    <div class="max-w-4xl mx-auto flex flex-wrap justify-center gap-6 text-center">
     <div>
      <div class="text-2xl font-bold" style="color: var(--color-primary);" id="available-count">
       100
      </div>
      <div class="text-sm opacity-70">
       Disponíveis
      </div>
     </div>
     <div>
      <div class="text-2xl font-bold" style="color: var(--color-secondary);" id="sold-count">
       0
      </div>
      <div class="text-sm opacity-70">
       Vendidos
      </div>
     </div>
     <div>
      <div class="text-2xl font-bold" style="color: var(--color-text);" id="total-count">
       100
      </div>
      <div class="text-sm opacity-70">
       Total
      </div>
     </div>
    </div>
   </div><!-- Main Content -->
   <main class="max-w-4xl mx-auto px-4 py-8"><!-- Legend -->
    <div class="flex flex-wrap justify-center gap-4 mb-6 text-sm">
     <div class="flex items-center gap-2">
      <div class="w-6 h-6 rounded-lg border-2" style="background: var(--color-surface); border-color: var(--color-primary);"></div><span>Disponível</span>
     </div>
     <div class="flex items-center gap-2">
      <div class="w-6 h-6 rounded-lg" style="background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));"></div><span>Vendido</span>
     </div>
     <div class="flex items-center gap-2">
      <div class="w-6 h-6 rounded-lg border-2" style="background: var(--color-primary); border-color: var(--color-text);"></div><span>Selecionado</span>
     </div>
    </div><!-- Numbers Grid -->
    <div id="numbers-grid" class="number-grid p-4 rounded-2xl" style="background: var(--color-surface); box-shadow: 0 4px 20px rgba(232, 164, 184, 0.2);"><!-- Numbers will be generated here -->
    </div><!-- Selected Numbers Summary -->
    <div id="selection-summary" class="hidden mt-6 p-4 rounded-2xl text-center" style="background: var(--color-surface); box-shadow: 0 4px 20px rgba(232, 164, 184, 0.2);">
     <p class="mb-2">Números selecionados: <strong id="selected-numbers-list"></strong></p>
     <p class="text-lg font-bold mb-4" style="color: var(--color-primary);">Total: <span id="total-price">R$ 0,00</span></p><button id="reserve-btn" class="px-8 py-3 rounded-full font-semibold text-white transition-all hover:scale-105" style="background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));"> Reservar Números 🎀 </button>
    </div><!-- PIX Info -->
    <div class="mt-8 p-6 rounded-2xl text-center" style="background: var(--color-surface); box-shadow: 0 4px 20px rgba(232, 164, 184, 0.2);">
     <h3 class="font-display text-xl font-semibold mb-4">💳 Pagamento via PIX</h3>
     <div class="p-4 rounded-xl mb-4" style="background: var(--color-bg);">
      <p class="text-sm opacity-70 mb-1">Chave PIX:</p>
      <p id="pix-key-display" class="font-mono font-bold break-all">pix@charifadalunna.com</p>
     </div><button id="copy-pix-btn" class="px-6 py-2 rounded-full text-sm font-semibold transition-all hover:scale-105" style="background: var(--color-primary); color: white;"> 📋 Copiar Chave PIX </button>
     <p class="mt-4 text-sm opacity-70">Após o pagamento, envie o comprovante via WhatsApp para confirmar sua reserva!</p>
    </div>
   </main><!-- Footer -->
   <footer class="py-6 px-4 text-center text-sm opacity-70" style="background: var(--color-surface);">
    <p>Feito com 💕 para a chegada da Lunna</p>
   </footer>
  </div><!-- Reservation Modal -->
  <div id="reservation-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 modal-overlay">
   <div class="w-full max-w-md p-6 rounded-2xl" style="background: var(--color-surface);">
    <div class="text-center mb-6">
     <div class="text-4xl mb-2">
      🎀
     </div>
     <h2 class="font-display text-2xl font-bold">Reservar Números</h2>
     <p class="text-sm opacity-70 mt-1">Preencha seus dados para reservar</p>
    </div>
    <form id="reservation-form">
     <div class="mb-4"><label class="block text-sm font-semibold mb-2" for="buyer-name">Seu Nome</label> <input type="text" id="buyer-name" required class="w-full px-4 py-3 rounded-xl border-2 focus:outline-none transition-colors" style="border-color: var(--color-primary); background: var(--color-bg);" placeholder="Digite seu nome">
     </div>
     <div class="mb-4"><label class="block text-sm font-semibold mb-2" for="buyer-phone">WhatsApp</label> <input type="tel" id="buyer-phone" required class="w-full px-4 py-3 rounded-xl border-2 focus:outline-none transition-colors" style="border-color: var(--color-primary); background: var(--color-bg);" placeholder="(00) 00000-0000">
     </div>
     <div class="p-4 rounded-xl mb-6" style="background: var(--color-bg);">
      <p class="text-sm">Números: <strong id="modal-numbers"></strong></p>
      <p class="text-lg font-bold mt-1" style="color: var(--color-primary);">Total: <span id="modal-total"></span></p>
     </div>
     <div class="flex gap-3"><button type="button" id="cancel-modal-btn" class="flex-1 px-4 py-3 rounded-xl font-semibold transition-all hover:opacity-80" style="background: var(--color-bg);"> Cancelar </button> <button type="submit" id="confirm-btn" class="flex-1 px-4 py-3 rounded-xl font-semibold text-white transition-all hover:scale-105" style="background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));"> Confirmar ✓ </button>
     </div>
    </form>
   </div>
  </div><!-- Toast Container -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-50"></div>
  <script>
    // ==================== CONFIGURAÇÕES GERAIS ====================
    const TOTAL_NUMBERS = 100;  // Quantidade total de números na rifa
    const PRICE_PER_NUMBER = 20; // Preço de cada número em reais
    
    // Configurações padrão do site (valores iniciais)
    const defaultConfig = {
      baby_name: 'Lunna',
      event_date: '15 de Março de 2025',
      ticket_price: 'R$ 20,00',
      pix_key: 'pix@charifadalunna.com',
      welcome_message: 'Ajude a preparar o quartinho da nossa princesinha! 💕',
      background_color: '#FFF5F7',
      surface_color: '#FFFFFF',
      text_color: '#4A3728',
      primary_color: '#E8A4B8',
      secondary_color: '#B8D4E8',
      font_family: 'Quicksand',
      font_size: 16
    };
    
    // ==================== VARIÁVEIS DE ESTADO ====================
    let purchasedNumbers = [];  // Números que já foram vendidos/reservados
    let selectedNumbers = [];   // Números selecionados pelo usuário atual
    let currentRecordCount = 0; // Total de registros no banco de dados
    
    // ==================== FUNÇÃO: INICIALIZAR GRADE DE NÚMEROS ====================
    /**
     * Cria e exibe todos os 100 números na tela
     * Cada número é um botão que pode ser clicado para seleção
     */
    function initializeGrid() {
      const grid = document.getElementById('numbers-grid');
      grid.innerHTML = ''; // Limpa a grade antiga
      
      // Loop para criar 100 botões (números de 1 a 100)
      for (let i = 1; i <= TOTAL_NUMBERS; i++) {
        const btn = document.createElement('button');
        btn.className = 'number-btn available'; // Começa com estilo "disponível"
        btn.dataset.number = i; // Armazena qual número este botão representa
        btn.textContent = i.toString().padStart(2, '0'); // Formata como "01", "02", etc
        btn.addEventListener('click', () => toggleNumber(i)); // Quando clica, alterna seleção
        grid.appendChild(btn); // Adiciona o botão à grade
      }
    }
    
    // ==================== FUNÇÃO: ALTERNAR SELEÇÃO DE NÚMERO ====================
    /**
     * Quando o usuário clica em um número:
     * - Se já está selecionado, deseleciona
     * - Se não está selecionado, seleciona
     * - Números já vendidos não podem ser selecionados
     */
    function toggleNumber(num) {
      // Não permite selecionar números que já foram vendidos
      if (purchasedNumbers.includes(num)) return;
      
      const btn = document.querySelector(`[data-number="${num}"]`);
      const index = selectedNumbers.indexOf(num);
      
      if (index > -1) {
        // Número já está selecionado, então desseleciona
        selectedNumbers.splice(index, 1);
        btn.classList.remove('selected');
        btn.classList.add('available');
      } else {
        // Número ainda não foi selecionado, então seleciona
        selectedNumbers.push(num);
        btn.classList.remove('available');
        btn.classList.add('selected');
      }
      
      // Atualiza o resumo de seleção na tela
      updateSelectionSummary();
    }
    
    // ==================== FUNÇÃO: ATUALIZAR RESUMO DE SELEÇÃO ====================
    /**
     * Mostra os números selecionados e o valor total
     * Exibe ou esconde a seção de resumo dependendo se há números selecionados
     */
    function updateSelectionSummary() {
      const summary = document.getElementById('selection-summary');
      const numbersList = document.getElementById('selected-numbers-list');
      const totalPrice = document.getElementById('total-price');
      
      if (selectedNumbers.length > 0) {
        // Tem números selecionados, então mostra o resumo
        summary.classList.remove('hidden');
        // Ordena os números de forma crescente
        const sorted = [...selectedNumbers].sort((a, b) => a - b);
        // Cria lista com formato "01, 02, 03"
        numbersList.textContent = sorted.map(n => n.toString().padStart(2, '0')).join(', ');
        // Calcula e exibe o preço total
        totalPrice.textContent = `R$ ${(selectedNumbers.length * PRICE_PER_NUMBER).toFixed(2).replace('.', ',')}`;
      } else {
        // Nenhum número selecionado, então esconde o resumo
        summary.classList.add('hidden');
      }
    }
    
    // ==================== FUNÇÃO: ATUALIZAR ESTATÍSTICAS ====================
    /**
     * Atualiza os números mostrados no topo da página:
     * - Quantos números foram vendidos
     * - Quantos números ainda estão disponíveis
     * - Total de números na rifa
     */
    function updateStats() {
      const soldCount = purchasedNumbers.length;
      const availableCount = TOTAL_NUMBERS - soldCount;
      
      document.getElementById('sold-count').textContent = soldCount;
      document.getElementById('available-count').textContent = availableCount;
      document.getElementById('total-count').textContent = TOTAL_NUMBERS;
    }
    
    // ==================== FUNÇÃO: ATUALIZAR ESTADO DA GRADE ====================
    /**
     * Atualiza o visual de cada botão na grade:
     * - Se foi vendido: muda para cor de "vendido"
     * - Se está selecionado: muda para cor de "selecionado"
     * - Caso contrário: volta para cor de "disponível"
     */
    function updateGridState() {
      const buttons = document.querySelectorAll('.number-btn');
      buttons.forEach(btn => {
        const num = parseInt(btn.dataset.number);
        if (purchasedNumbers.includes(num)) {
          // Número foi vendido
          btn.classList.remove('available', 'selected');
          btn.classList.add('sold');
        } else if (selectedNumbers.includes(num)) {
          // Número está selecionado
          btn.classList.remove('available', 'sold');
          btn.classList.add('selected');
        } else {
          // Número está disponível
          btn.classList.remove('sold', 'selected');
          btn.classList.add('available');
        }
      });
    }
    
    // ==================== FUNÇÃO: MOSTRAR MENSAGEM FLUTUANTE ====================
    /**
     * Exibe uma mensagem temporária no topo da tela
     * Pode ser de sucesso (verde com gradiente) ou erro (vermelho)
     * Desaparece automaticamente após 3 segundos
     */
    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      toast.className = 'toast px-6 py-3 rounded-full text-white font-semibold shadow-lg';
      // Define a cor da mensagem: gradiente para sucesso, vermelho para erro
      toast.style.background = type === 'success' 
        ? 'linear-gradient(135deg, #E8A4B8, #B8D4E8)' 
        : '#ef4444';
      toast.textContent = message;
      container.appendChild(toast);
      
      // Remove a mensagem após 3 segundos
      setTimeout(() => toast.remove(), 3000);
    }
    
    // ==================== CONTROLE DO MODAL E BOTÕES ====================
    const modal = document.getElementById('reservation-modal');
    const reserveBtn = document.getElementById('reserve-btn');
    const cancelBtn = document.getElementById('cancel-modal-btn');
    const form = document.getElementById('reservation-form');
    
    // ==================== EVENTO: CLIQUE NO BOTÃO "RESERVAR NÚMEROS" ====================
    /**
     * Quando o usuário clica em "Reservar Números":
     * - Verifica se tem números selecionados
     * - Verifica se não atingiu o limite máximo de 999 reservas
     * - Abre o modal para o usuário preencher nome e WhatsApp
     */
    reserveBtn.addEventListener('click', () => {
      if (selectedNumbers.length === 0) return; // Sem seleção, não faz nada
      
      // Verifica se não vai ultrapassar o limite de 999 registros
      if (currentRecordCount + selectedNumbers.length > 999) {
        showToast('Limite de reservas atingido!', 'error');
        return;
      }
      
      // Prepara os dados para mostrar no modal
      const sorted = [...selectedNumbers].sort((a, b) => a - b);
      document.getElementById('modal-numbers').textContent = sorted.map(n => n.toString().padStart(2, '0')).join(', ');
      document.getElementById('modal-total').textContent = `R$ ${(selectedNumbers.length * PRICE_PER_NUMBER).toFixed(2).replace('.', ',')}`;
      
      // Abre o modal
      modal.classList.remove('hidden');
    });
    
    // ==================== EVENTO: CLIQUE NO BOTÃO "CANCELAR" DO MODAL ====================
    /**
     * Quando o usuário clica em "Cancelar", fecha o modal
     */
    cancelBtn.addEventListener('click', () => {
      modal.classList.add('hidden');
    });
    
    // ==================== EVENTO: ENVIO DO FORMULÁRIO DE RESERVA ====================
    /**
     * Quando o usuário submete o formulário:
     * - Valida se preencheu nome e WhatsApp
     * - Salva cada número selecionado no banco de dados
     * - Mostra mensagem de sucesso
     * - Fecha o modal e limpa a seleção
     */
    form.addEventListener('submit', async (e) => {
      e.preventDefault(); // Evita recarregar a página
      
      // Pega os valores do formulário
      const name = document.getElementById('buyer-name').value.trim();
      const phone = document.getElementById('buyer-phone').value.trim();
      
      // Valida se os campos estão preenchidos
      if (!name || !phone) {
        showToast('Preencha todos os campos!', 'error');
        return;
      }
      
      // Desativa o botão enquanto salva (evita cliques duplicados)
      const confirmBtn = document.getElementById('confirm-btn');
      confirmBtn.disabled = true;
      confirmBtn.textContent = 'Salvando...';
      
      try {
        // Cria um registro para cada número selecionado
        for (const num of selectedNumbers) {
          const result = await window.dataSdk.create({
            number: num,
            buyer_name: name,
            buyer_phone: phone,
            purchased_at: new Date().toISOString() // Data/hora da compra
          });
          
          // Se falhou ao salvar, mostra erro
          if (!result.isOk) {
            showToast('Erro ao reservar números. Tente novamente.', 'error');
            confirmBtn.disabled = false;
            confirmBtn.textContent = 'Confirmar ✓';
            return;
          }
        }
        
        // Sucesso! Mostra mensagem e limpa tudo
        showToast(`🎉 ${selectedNumbers.length} número(s) reservado(s) com sucesso!`);
        selectedNumbers = [];
        updateSelectionSummary();
        modal.classList.add('hidden');
        form.reset(); // Limpa os campos do formulário
        
      } catch (error) {
        showToast('Erro ao salvar. Tente novamente.', 'error');
      }
      
      // Reativa o botão
      confirmBtn.disabled = false;
      confirmBtn.textContent = 'Confirmar ✓';
    });
    
    // ==================== EVENTO: COPIAR CHAVE PIX ====================
    /**
     * Quando o usuário clica em "Copiar Chave PIX":
     * - Copia a chave PIX para a área de transferência
     * - Mostra mensagem de confirmação
     */
    document.getElementById('copy-pix-btn').addEventListener('click', async () => {
      const pixKey = document.getElementById('pix-key-display').textContent;
      try {
        await navigator.clipboard.writeText(pixKey);
        showToast('✓ Chave PIX copiada!');
      } catch {
        showToast('Não foi possível copiar', 'error');
      }
    });
    
    // ==================== HANDLER DO DATA SDK ====================
    /**
     * Esta função é chamada automaticamente quando os dados mudam no banco
     * Atualiza a lista de números vendidos e atualiza a interface
     */
    const dataHandler = {
      onDataChanged(data) {
        // Atualiza o total de registros
        currentRecordCount = data.length;
        
        // Extrai apenas os números dos registros (quais foram vendidos)
        purchasedNumbers = data.map(record => record.number);
        
        // Remove números já vendidos da seleção do usuário
        selectedNumbers = selectedNumbers.filter(n => !purchasedNumbers.includes(n));
        
        // Atualiza toda a interface com os novos dados
        updateGridState();
        updateStats();
        updateSelectionSummary();
      }
    };
    
    // ==================== FUNÇÃO: ATUALIZAR INTERFACE VISUAL ====================
    /**
     * Esta função é chamada quando o usuário edita as configurações
     * Atualiza cores, fontes e textos na página
     */
    async function onConfigChange(config) {
      // Pega os valores de configuração (ou usa os padrões)
      const babyName = config.baby_name || defaultConfig.baby_name;
      const eventDate = config.event_date || defaultConfig.event_date;
      const ticketPrice = config.ticket_price || defaultConfig.ticket_price;
      const pixKey = config.pix_key || defaultConfig.pix_key;
      const welcomeMessage = config.welcome_message || defaultConfig.welcome_message;
      
      // Pega as cores de configuração
      const bgColor = config.background_color || defaultConfig.background_color;
      const surfaceColor = config.surface_color || defaultConfig.surface_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const primaryColor = config.primary_color || defaultConfig.primary_color;
      const secondaryColor = config.secondary_color || defaultConfig.secondary_color;
      
      // Atualiza as variáveis CSS de cor (isso muda as cores em todo o site)
      document.documentElement.style.setProperty('--color-bg', bgColor);
      document.documentElement.style.setProperty('--color-surface', surfaceColor);
      document.documentElement.style.setProperty('--color-text', textColor);
      document.documentElement.style.setProperty('--color-primary', primaryColor);
      document.documentElement.style.setProperty('--color-secondary', secondaryColor);
      
      // Atualiza a cor de fundo e texto do body
      document.body.style.background = bgColor;
      document.body.style.color = textColor;
      
      // Atualiza a fonte e tamanho da fonte
      const fontFamily = config.font_family || defaultConfig.font_family;
      const fontSize = config.font_size || defaultConfig.font_size;
      document.body.style.fontFamily = `${fontFamily}, Quicksand, sans-serif`;
      document.body.style.fontSize = `${fontSize}px`;
      
      // Atualiza os textos na página
      document.getElementById('main-title').textContent = `Chá Rifa da ${babyName}`;
      document.getElementById('welcome-text').textContent = welcomeMessage;
      document.getElementById('event-date-display').textContent = eventDate;
      document.getElementById('ticket-price-display').textContent = ticketPrice;
      document.getElementById('pix-key-display').textContent = pixKey;
    }
    
    // ==================== FUNÇÃO: DEFINIR CORES EDITÁVEIS ====================
    /**
     * Define quais cores podem ser editadas pelo usuário no painel de edição
     * Retorna um array com 5 cores que podem ser customizadas
     */
    function mapToCapabilities(config) {
      return {
        recolorables: [
          // Cor 1: Fundo geral
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          // Cor 2: Superfícies (cards, caixas)
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              window.elementSdk.setConfig({ surface_color: value });
            }
          },
          // Cor 3: Texto
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          },
          // Cor 4: Cor primária (botões principais)
          {
            get: () => config.primary_color || defaultConfig.primary_color,
            set: (value) => {
              config.primary_color = value;
              window.elementSdk.setConfig({ primary_color: value });
            }
          },
          // Cor 5: Cor secundária (acentos)
          {
            get: () => config.secondary_color || defaultConfig.secondary_color,
            set: (value) => {
              config.secondary_color = value;
              window.elementSdk.setConfig({ secondary_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            window.elementSdk.setConfig({ font_family: value });
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            window.elementSdk.setConfig({ font_size: value });
          }
        }
      };
    }
    
    // ==================== FUNÇÃO: MAPEAR VALORES DO PAINEL DE EDIÇÃO ====================
    /**
     * Retorna os valores que aparecem no painel de edição
     * Permite que o usuário edite textos como nome do bebê, data, etc
     */
    function mapToEditPanelValues(config) {
      return new Map([
        ['baby_name', config.baby_name || defaultConfig.baby_name],
        ['event_date', config.event_date || defaultConfig.event_date],
        ['ticket_price', config.ticket_price || defaultConfig.ticket_price],
        ['pix_key', config.pix_key || defaultConfig.pix_key],
        ['welcome_message', config.welcome_message || defaultConfig.welcome_message]
      ]);
    }
    
    // ==================== FUNÇÃO: INICIALIZAR TUDO ====================
    /**
     * Função principal que executa quando a página carrega
     * Inicializa a grade de números, SDKs e carrega os dados
     */
    async function init() {
      // Cria todos os botões de números
      initializeGrid();
      // Mostra as estatísticas iniciais
      updateStats();
      
      // Inicializa o SDK de elementos (para editar cores e textos)
      if (window.elementSdk) {
        window.elementSdk.init({
          defaultConfig,
          onConfigChange,
          mapToCapabilities,
          mapToEditPanelValues
        });
      }
      
      // Inicializa o SDK de dados (para salvar as reservas no banco)
      if (window.dataSdk) {
        const result = await window.dataSdk.init(dataHandler);
        if (!result.isOk) {
          console.error('Failed to initialize Data SDK');
        }
      }
      
      // Remove o preloader após carregamento completo
      hidePreloader();
    }
    
    // ==================== FUNÇÃO: ESCONDER PRELOADER ====================
    /**
     * Remove a tela de carregamento após a página estar pronta
     * Mostra a página principal com suavidade
     */
    function hidePreloader() {
      const preloader = document.getElementById('preloader');
      if (preloader) {
        setTimeout(() => {
          preloader.classList.add('hidden');
        }, 3800);
      }
    }
    
    // ==================== EXECUÇÃO INICIAL ====================
    // Chama a função de inicialização quando a página termina de carregar
    init();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9dc2d30627526396',t:'MTc3MzQ4NjU0Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
