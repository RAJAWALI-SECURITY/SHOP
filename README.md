<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ANONYMOUS STORE</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; background-color: #e0e7ff; color: #1f2937; margin: 0; padding: 1.5rem; }
        .container { max-width: 1120px; margin: 0 auto; }
        .card { background-color: white; border-radius: 0.75rem; box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1); padding: 1.5rem; margin-bottom: 1.5rem; }
        .flex { display: flex; }
        .items-center { align-items: center; }
        .justify-between { justify-content: space-between; }
        .grid { display: grid; gap: 1.5rem; }
        .grid-cols-1 { grid-template-columns: repeat(1, minmax(0, 1fr)); }
        .grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
        .grid-cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
        .text-center { text-align: center; }
        .text-2xl { font-size: 1.5rem; line-height: 2rem; }
        .text-3xl { font-size: 1.875rem; line-height: 2.25rem; }
        .font-bold { font-weight: 700; }
        .text-gray-600 { color: #4b5563; }
        .text-gray-800 { color: #1f2937; }
        .text-indigo-600 { color: #4f46e5; }
        .text-white { color: #ffffff; }
        .bg-white { background-color: #ffffff; }
        .bg-indigo-600 { background-color: #4f46e5; }
        .bg-indigo-700 { background-color: #4338ca; }
        .bg-red-500 { background-color: #ef4444; }
        .bg-red-600 { background-color: #dc2626; }
        .bg-green-600 { background-color: #16a34a; }
        .bg-green-700 { background-color: #15803d; }
        .bg-gray-50 { background-color: #f9fafb; }
        .bg-yellow-50 { background-color: #fefce8; }
        .bg-yellow-100 { background-color: #fef3c7; }
        .bg-blue-50 { background-color: #eff6ff; }
        .bg-blue-100 { background-color: #dbeafe; }
        .p-4 { padding: 1rem; }
        .p-6 { padding: 1.5rem; }
        .p-8 { padding: 2rem; }
        .px-4 { padding-left: 1rem; padding-right: 1rem; }
        .py-2 { padding-top: 0.5rem; padding-bottom: 0.5rem; }
        .py-3 { padding-top: 0.75rem; padding-bottom: 0.75rem; }
        .mb-2 { margin-bottom: 0.5rem; }
        .mb-4 { margin-bottom: 1rem; }
        .mb-6 { margin-bottom: 1.5rem; }
        .rounded-lg { border-radius: 0.5rem; }
        .rounded-xl { border-radius: 0.75rem; }
        .border { border-width: 1px; }
        .border-dashed { border-style: dashed; }
        .border-gray-300 { border-color: #d1d5db; }
        .w-full { width: 100%; }
        .space-y-4 > * + * { margin-top: 1rem; }
        .cursor-pointer { cursor: pointer; }
        .hover\:bg-indigo-700:hover { background-color: #4338ca; }
        .hover\:bg-red-600:hover { background-color: #dc2626; }
        .hover\:bg-green-700:hover { background-color: #15803d; }
        .transition { transition-property: color, background-color, border-color, text-decoration-color, fill, stroke; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 150ms; }
        .fixed { position: fixed; }
        .inset-0 { top: 0; right: 0; bottom: 0; left: 0; }
        .z-50 { z-index: 50; }
        .right-0 { right: 0; }
        .top-0 { top: 0; }
        .max-w-md { max-width: 28rem; }
        .overflow-y-auto { overflow-y: auto; }
        input, button { font-family: inherit; }
        input[type="password"], input[type="number"], input[type="text"] { width: 100%; padding: 0.5rem 1rem; border: 1px solid #d1d5db; border-radius: 0.5rem; box-sizing: border-box; }
        button { padding: 0.5rem 1rem; border-radius: 0.5rem; font-weight: 600; cursor: pointer; border: none; }
        button:disabled { background-color: #d1d5db; color: #6b7280; cursor: not-allowed; }
        .modal-overlay { background-color: rgba(0, 0, 0, 0.5); }
        .modal-content { background-color: white; border-radius: 0.75rem; box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25); padding: 2rem; }
        .cart-sidebar { position: absolute; right: 0; top: 0; height: 100%; width: 100%; max-width: 28rem; background-color: white; box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25); }
        @media (min-width: 768px) { .grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
        @media (min-width: 1024px) { .grid-cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    </style>
</head>
<body>

<div id="app"></div>

<script>
    // --- STATE & CONSTANTS ---
    const ADMIN_PASSWORD = '595080470';
    const DANA_NUMBER = '085867869358';
    const DANA_NAME = 'Rafi';

    let state = {
        isAdmin: false,
        password: '',
        files: [],
        cart: [],
        purchasedFiles: [],
        showCart: false,
        showLogin: true,
        showPayment: false,
        showWaitingNotification: false,
    };

    // --- INITIALIZATION ---
    function init() {
        const savedFiles = localStorage.getItem('sellerFiles');
        if (savedFiles) {
            state.files = JSON.parse(savedFiles);
        }
        const savedPurchases = localStorage.getItem('userPurchases');
        if (savedPurchases) {
            state.purchasedFiles = JSON.parse(savedPurchases);
        }
        
        render();
        document.getElementById('app').addEventListener('click', handleAppClick);
    }
    
    function handleAppClick(event) {
        const target = event.target.closest('button');
        if (!target) return;

        const action = target.dataset.action;
        const id = target.dataset.id; // ID sekarang adalah string
        const orderId = target.dataset.orderId;

        switch (action) {
            case 'login': handleLogin(); break;
            case 'logout': handleLogout(); break;
            case 'delete-file': deleteFile(id); break;
            case 'add-to-cart': addToCart(id); break;
            case 'remove-from-cart': removeFromCart(id); break;
            case 'download-file': downloadFile(id); break;
            case 'toggle-cart': toggleCart(); break;
            case 'checkout': handleCheckout(); break;
            case 'confirm-payment': confirmPayment(); break;
            case 'approve-payment': approvePayment(orderId); break;
            case 'save-files': saveFiles(); break;
        }
    }

    // --- RENDERING ---
    function render() {
        const app = document.getElementById('app');
        if (state.showLogin && !state.isAdmin) {
            app.innerHTML = renderLoginView();
        } else if (state.isAdmin) {
            app.innerHTML = renderAdminView();
        } else {
            app.innerHTML = renderBuyerView();
        }
    }

    function renderLoginView() {
        return `
            <div class="flex items-center justify-center" style="min-height: 100vh;">
                <div class="card" style="max-width: 28rem; width: 100%;">
                    <div class="text-center mb-8">
                        <div style="font-size: 4rem;">🔒</div>
                        <h2 class="text-3xl font-bold text-gray-800 mb-2">Login Penjual</h2>
                        <p class="text-gray-600">Masukkan password untuk mengakses panel penjual</p>
                    </div>
                    <div class="mb-6">
                        <input type="password" id="password-input" placeholder="Password" class="w-full">
                    </div>
                    <button data-action="login" class="w-full bg-indigo-600 text-white py-3 rounded-lg font-semibold hover:bg-indigo-700 transition mb-4">Login</button>
                    <button onclick="state.showLogin = false; render();" class="w-full text-gray-600 hover:text-gray-800 text-sm underline">Lanjut sebagai Pembeli</button>
                </div>
            </div>
        `;
    }

    function renderBuyerView() {
        const totalPrice = state.cart.reduce((sum, item) => sum + Number(item.price), 0);
        const formatPrice = (price) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(price);
        
        return `
            <div class="container">
                <div class="card flex items-center justify-between">
                    <div>
                        <h1 class="text-3xl font-bold text-gray-800">ANONYMOUS STORE</h1>
                        <p class="text-gray-600">DI SINI TERSEDIA TOOLS DAN FILE SIAP PAKAI UNTUK CYBER DIGITAL</p>
                    </div>
                    <div class="flex items-center space-x-4">
                        <button data-action="toggle-cart" class="relative bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700 transition flex items-center space-x-2">
                            🛒 <span>Keranjang</span>
                            ${state.cart.length > 0 ? `<span class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs font-bold">${state.cart.length}</span>` : ''}
                        </button>
                        <button onclick="state.showLogin = true; render();" class="text-gray-600 hover:text-gray-800 text-sm underline">Login Penjual</button>
                    </div>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
                    ${state.files.map(file => {
                        const isPurchased = state.purchasedFiles.find(item => item.id === file.id);
                        const inCart = state.cart.find(item => item.id === file.id);
                        return `
                            <div class="card" style="overflow: hidden;">
                                <div style="background: linear-gradient(to bottom right, #4f46e5, #a855f7); height: 8rem; display: flex; align-items: center; justify-content: center;">
                                    <span style="font-size: 4rem; color: white;">${isPurchased ? '🔓' : '🔒'}</span>
                                </div>
                                <div class="p-6">
                                    <div class="flex items-start justify-between mb-2">
                                        <h3 class="text-lg font-bold text-gray-800">${file.name}</h3>
                                        ${isPurchased ? '<span class="bg-green-100 text-green-600 px-2 py-1 rounded text-xs font-medium">Terbeli</span>' : ''}
                                    </div>
                                    <p class="text-gray-600 text-sm mb-3">${file.description || 'Tidak ada deskripsi'}</p>
                                    <p class="text-sm text-gray-500 mb-4">📦 ${file.size}</p>
                                    <div class="flex items-center justify-between">
                                        <span class="text-xl font-bold text-indigo-600">${formatPrice(file.price)}</span>
                                        ${isPurchased ? `
                                            <button data-action="download-file" data-id="${file.id}" class="bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700 transition flex items-center space-x-2">
                                                ⬇️ <span>Download</span>
                                            </button>
                                        ` : `
                                            <button data-action="add-to-cart" data-id="${file.id}" ${inCart ? 'disabled' : ''} class="px-4 py-2 rounded-lg transition flex items-center space-x-2 ${inCart ? 'bg-gray-300 text-gray-600 cursor-not-allowed' : 'bg-indigo-600 text-white hover:bg-indigo-700'}">
                                                🛒 <span>${inCart ? 'Di Keranjang' : 'Beli'}</span>
                                            </button>
                                        `}
                                    </div>
                                </div>
                            </div>
                        `;
                    }).join('')}
                </div>
                ${state.files.length === 0 ? `<div class="card text-center p-12">📄 <p class="text-gray-500">Belum ada file tersedia</p></div>` : ''}
                ${state.showCart ? `
                    <div class="fixed inset-0 modal-overlay z-50" data-action="toggle-cart"></div>
                    <div class="cart-sidebar z-50">
                        <div class="p-6">
                            <div class="flex items-center justify-between mb-6">
                                <h2 class="text-2xl font-bold text-gray-800">Keranjang</h2>
                                <button data-action="toggle-cart" class="text-gray-500 hover:text-gray-700">❌</button>
                            </div>
                            ${state.cart.length === 0 ? `<div class="text-center py-16">🛒 <p class="text-gray-500">Keranjang kosong</p></div>` : `
                                <div class="space-y-4 mb-6">
                                    ${state.cart.map(item => `
                                        <div class="flex items-center justify-between bg-gray-50 p-4 rounded-lg">
                                            <div>
                                                <h3 class="font-semibold text-gray-800">${item.name}</h3>
                                                <p class="text-indigo-600 font-medium">${formatPrice(item.price)}</p>
                                            </div>
                                            <button data-action="remove-from-cart" data-id="${item.id}" class="text-red-500 hover:text-red-700">❌</button>
                                        </div>
                                    `).join('')}
                                </div>
                                <div class="border-t pt-4">
                                    <div class="flex items-center justify-between mb-4">
                                        <span class="text-lg font-semibold">Total:</span>
                                        <span class="text-2xl font-bold text-indigo-600">${formatPrice(totalPrice)}</span>
                                    </div>
                                    <button data-action="checkout" class="w-full bg-indigo-600 text-white py-3 rounded-lg font-semibold hover:bg-indigo-700 transition">Checkout</button>
                                </div>
                            `}
                        </div>
                    </div>
                ` : ''}
                ${state.showPayment ? `
                    <div class="fixed inset-0 modal-overlay z-50 flex items-center justify-center p-4">
                        <div class="modal-content" style="max-width: 28rem; width: 100%;">
                            <div class="text-center">
                                <div class="bg-blue-100 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-4">💰</div>
                                <h2 class="text-2xl font-bold text-gray-800 mb-2">Pembayaran DANA</h2>
                                <p class="text-sm text-gray-600 mb-6">Transfer ke akun DANA di bawah ini</p>
                                <div class="bg-blue-50 rounded-lg p-6 mb-6 text-left">
                                    <div class="space-y-4">
                                        <div><p class="text-xs text-gray-600 mb-1">Nomor DANA</p><div class="flex items-center justify-between bg-white rounded-lg p-3"><p class="text-lg font-bold text-gray-800">${DANA_NUMBER}</p><button onclick="navigator.clipboard.writeText('${DANA_NUMBER}'); alert('Nomor DANA berhasil disalin!');" class="text-blue-600 text-xs font-semibold hover:text-blue-700">Salin</button></div></div>
                                        <div><p class="text-xs text-gray-600 mb-1">Nama Penerima</p><div class="bg-white rounded-lg p-3"><p class="font-semibold text-gray-800">${DANA_NAME}</p></div></div>
                                        <div><p class="text-xs text-gray-600 mb-1">Total Pembayaran</p><div class="bg-white rounded-lg p-3"><p class="text-2xl font-bold text-blue-600">${formatPrice(totalPrice)}</p></div></div>
                                    </div>
                                </div>
                                <button data-action="confirm-payment" class="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700 transition mb-3">✓ Sudah Transfer</button>
                                <button onclick="state.showPayment = false; render();" class="w-full text-gray-600 hover:text-gray-800 text-sm">Batal</button>
                            </div>
                        </div>
                    </div>
                ` : ''}
                ${state.showWaitingNotification ? `
                    <div class="fixed inset-0 bg-black bg-opacity-60 z-50 flex items-center justify-center p-4">
                        <div class="modal-content text-center" style="max-width: 28rem; width: 100%;">
                            <div class="animate-pulse mb-6">⏳</div>
                            <h2 class="text-2xl font-bold text-gray-800 mb-4">MOHON TUNGGU SEBENTAR</h2>
                            <p class="text-lg font-semibold text-yellow-600 mb-6">PESANAN AKAN DI KONFIRMASI<br/>HARAP MENUNGGU</p>
                            <button onclick="state.showWaitingNotification = false; render();" class="w-full bg-indigo-600 text-white py-3 rounded-lg font-semibold hover:bg-indigo-700 transition">Mengerti</button>
                        </div>
                    </div>
                ` : ''}
            </div>
        `;
    }

    function renderAdminView() {
        const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');
        return `
            <div class="container">
                <div class="card flex items-center justify-between">
                    <div>
                        <h1 class="text-3xl font-bold text-gray-800">Panel Penjual</h1>
                        <p class="text-gray-600">Kelola file untuk dijual</p>
                    </div>
                    <button data-action="logout" class="bg-red-500 text-white px-4 py-2 rounded-lg hover:bg-red-600 transition flex items-center space-x-2">🚪 <span>Logout</span></button>
                </div>
                ${pendingPayments.length > 0 ? `
                    <div class="bg-yellow-50 border-2 border-yellow-300 rounded-xl p-6">
                        <h2 class="text-xl font-bold text-yellow-800 mb-4">⏳ Pembayaran Menunggu Verifikasi (${pendingPayments.length})</h2>
                        <div class="space-y-3">
                            ${pendingPayments.map((payment) => `
                                <div class="bg-white rounded-lg p-4 border border-yellow-200">
                                    <div class="flex items-start justify-between mb-2">
                                        <div>
                                            <p class="font-semibold text-gray-800">Order: ${payment.orderData.orderId}</p>
                                            <p class="text-sm text-gray-600">${payment.orderData.timestamp}</p>
                                            <p class="text-lg font-bold text-blue-600 mt-1">${formatPrice(payment.orderData.total)}</p>
                                        </div>
                                        <button data-action="approve-payment" data-order-id="${payment.orderData.orderId}" class="bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700 transition text-sm font-semibold">✓ Setujui</button>
                                    </div>
                                    <div class="text-xs text-gray-600 mt-2">
                                        <p class="font-semibold mb-1">Item:</p>
                                        ${payment.cart.map((item) => `<p>• ${item.name}</p>`).join('')}
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                ` : ''}
                <div class="card">
                    <label for="file-upload" class="flex flex-col items-center justify-center border-2 border-dashed border-indigo-300 rounded-lg p-12 cursor-pointer hover:border-indigo-500 transition">
                        <span style="font-size: 4rem;" class="text-indigo-500 mb-4">📤</span>
                        <span class="text-lg font-semibold text-gray-700 mb-2">Upload File</span>
                        <span class="text-sm text-gray-500">Klik untuk memilih file</span>
                        <input type="file" id="file-upload" multiple onchange="handleFileUpload(event)" class="hidden" />
                    </label>
                </div>
                ${state.files.length > 0 ? `
                    <div class="card">
                        <h2 class="text-2xl font-bold text-gray-800 mb-6">File Dijual (${state.files.length})</h2>
                        <div class="space-y-4">
                            ${state.files.map(file => `
                                <div class="border border-gray-200 rounded-lg p-6">
                                    <div class="flex items-start justify-between mb-4">
                                        <div class="flex items-center space-x-3">
                                            <span style="font-size: 2rem;" class="text-indigo-500">📄</span>
                                            <div>
                                                <h3 class="font-semibold text-gray-800">${file.name}</h3>
                                                <p class="text-sm text-gray-500">${file.size}</p>
                                            </div>
                                        </div>
                                        <button data-action="delete-file" data-id="${file.id}" class="text-red-500 hover:text-red-700">🗑️</button>
                                    </div>
                                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700 mb-2">Harga (Rp)</label>
                                            <input type="number" value="${file.price}" onchange="updateFile('${file.id}', 'price', this.value)" placeholder="50000" class="w-full">
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700 mb-2">Deskripsi</label>
                                            <input type="text" value="${file.description}" onchange="updateFile('${file.id}', 'description', this.value)" placeholder="Deskripsi produk..." class="w-full">
                                        </div>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                        <button data-action="save-files" class="w-full mt-6 bg-indigo-600 text-white py-3 rounded-lg font-semibold hover:bg-indigo-700 transition flex items-center justify-center space-x-2">
                            💾 <span>Simpan Perubahan</span>
                        </button>
                    </div>
                ` : ''}
            </div>
        `;
    }
    
    // --- EVENT HANDLERS ---
    function handleLogin() {
        const passwordInput = document.getElementById('password-input');
        if (passwordInput.value === ADMIN_PASSWORD) {
            state.isAdmin = true;
            state.showLogin = false;
            state.password = '';
            render();
        } else {
            alert('Password salah!');
        }
    }

    function handleLogout() {
        state.isAdmin = false;
        state.showLogin = true;
        render();
    }

    function handleFileUpload(e) {
        const uploadedFiles = Array.from(e.target.files);
        const newFiles = uploadedFiles.map(file => {
            const reader = new FileReader();
            return new Promise((resolve) => {
                reader.onload = (event) => {
                    resolve({
                        // PERBAIKAN: ID sekarang string untuk konsistensi
                        id: Date.now().toString(),
                        name: file.name,
                        size: (file.size / (1024 * 1024)).toFixed(2) + ' MB',
                        price: 0,
                        description: '',
                        fileData: event.target.result,
                        type: file.type
                    });
                };
                reader.readAsDataURL(file);
            });
        });

        Promise.all(newFiles).then(results => {
            state.files = [...state.files, ...results];
            render();
        });
    }

    function updateFile(id, field, value) {
        const file = state.files.find(f => f.id === id);
        if (file) {
            file[field] = value;
        }
    }

    function deleteFile(id) {
        if (confirm('Apakah Anda yakin ingin menghapus file ini?')) {
            state.files = state.files.filter(file => file.id !== id);
            render();
        }
    }

    function saveFiles() {
        localStorage.setItem('sellerFiles', JSON.stringify(state.files));
        alert('File berhasil disimpan untuk dijual!');
    }

    function toggleCart() {
        state.showCart = !state.showCart;
        render();
    }

    function addToCart(id) {
        const file = state.files.find(f => f.id === id);
        if (file && !state.cart.find(item => item.id === id) && !state.purchasedFiles.find(item => item.id === id)) {
            state.cart.push(file);
            render();
        }
    }

    function removeFromCart(id) {
        state.cart = state.cart.filter(item => item.id !== id);
        render();
    }

    function handleCheckout() {
        if (state.cart.length === 0) return;
        state.showPayment = true;
        render();
    }

    function downloadFile(id) {
        const file = state.files.find(f => f.id === id);
        if (file) {
            const link = document.createElement('a');
            link.href = file.fileData;
            link.download = file.name;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }
    }

    function confirmPayment() {
        const confirmed = window.confirm(
            'Apakah Anda sudah mengirim pembayaran ke DANA?\n\n' +
            'Nomor DANA: ' + DANA_NUMBER + '\n' +
            'Nama: ' + DANA_NAME + '\n' +
            'Total: ' + formatPrice(state.cart.reduce((sum, item) => sum + Number(item.price), 0)) + '\n\n' +
            'Klik OK jika sudah transfer'
        );
        
        if (confirmed) {
            const orderData = {
                items: state.cart.map(item => ({ name: item.name, price: item.price, quantity: 1 })),
                total: state.cart.reduce((sum, item) => sum + Number(item.price), 0),
                orderId: 'ORDER-' + Date.now(),
                timestamp: new Date().toLocaleString('id-ID')
            };
            
            const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');
            pendingPayments.push({ cart: [...state.cart], orderData, paymentDate: new Date().toISOString(), status: 'pending_verification' });
            localStorage.setItem('pendingPayments', JSON.stringify(pendingPayments));
            
            state.showPayment = false;
            state.showWaitingNotification = true;
            render();

            setTimeout(() => {
                state.showWaitingNotification = false;
                state.cart = [];
                render();
            }, 5000);
        }
    }

    function approvePayment(orderId) {
        const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');
        const payment = pendingPayments.find(p => p.orderData.orderId === orderId);
        
        if (payment) {
            state.purchasedFiles = [...state.purchasedFiles, ...payment.cart];
            localStorage.setItem('userPurchases', JSON.stringify(state.purchasedFiles));
            
            const updated = pendingPayments.filter(p => p.orderData.orderId !== orderId);
            localStorage.setItem('pendingPayments', JSON.stringify(updated));
            
            alert('Pembayaran disetujui! File sudah bisa didownload oleh pembeli.');
            render();
        }
    }

    function formatPrice(price) {
        return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(price);
    }

    // --- START THE APP ---
    document.addEventListener('DOMContentLoaded', init);

</script>

</body>
</html># SHOP
SELLING FILE AND TOOLS
