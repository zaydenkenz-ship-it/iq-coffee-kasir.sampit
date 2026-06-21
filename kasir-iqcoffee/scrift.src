import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, onSnapshot, doc, setDoc, addDoc, updateDoc, deleteDoc } from 'firebase/firestore';
import { 
  Coffee, ShoppingCart, Plus, Minus, Trash2, Settings, History, 
  Package, Check, X, Printer, QrCode, Banknote, LogOut, Star, UserCircle, 
  TrendingUp, Activity
} from 'lucide-react';

// --- Firebase Setup ---
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'iq-coffee-app-id';

// --- CSS for Thermal Print ---
const printStyles = `
  @media print {
    body * { visibility: hidden; }
    #printable-receipt, #printable-receipt * { visibility: visible; }
    #printable-receipt { position: absolute; left: 0; top: 0; width: 100%; margin: 0; padding: 0; }
    .no-print { display: none !important; }
  }
`;

export default function App() {
  const [user, setUser] = useState(null);
  const [role, setRole] = useState(null); // 'owner', 'admin', 'cashier'
  const [activeTab, setActiveTab] = useState('pos');

  // State Data
  const [menus, setMenus] = useState([]);
  const [materials, setMaterials] = useState([]);
  const [transactions, setTransactions] = useState([]);

  // State Auth/Login
  const [loginRole, setLoginRole] = useState('');
  const [password, setPassword] = useState('');
  const [loginError, setLoginError] = useState('');

  // POS State
  const [cart, setCart] = useState([]);
  const [paymentModal, setPaymentModal] = useState(false);
  const [paymentMethod, setPaymentMethod] = useState('cash'); // cash, qris
  const [amountPaid, setAmountPaid] = useState('');
  const [receiptData, setReceiptData] = useState(null);

  // Management States
  const [isEditingMenu, setIsEditingMenu] = useState(false);
  const [currentMenu, setCurrentMenu] = useState(null);
  const [isEditingMaterial, setIsEditingMaterial] = useState(false);
  const [currentMaterial, setCurrentMaterial] = useState(null);

  // Initialize Firebase Auth
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error('Auth error:', error);
      }
    };
    initAuth();

    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // Fetch Data
  useEffect(() => {
    if (!user) return;

    const publicCol = (name) => collection(db, 'artifacts', appId, 'public', 'data', name);

    const unsubMenus = onSnapshot(publicCol('menus'), (snapshot) => {
      setMenus(snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })));
    }, console.error);

    const unsubMaterials = onSnapshot(publicCol('materials'), (snapshot) => {
      setMaterials(snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })));
    }, console.error);

    const unsubTransactions = onSnapshot(publicCol('transactions'), (snapshot) => {
      // Sort desc by timestamp
      const txs = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      txs.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
      setTransactions(txs);
    }, console.error);

    // Inject print styles
    const styleSheet = document.createElement("style");
    styleSheet.innerText = printStyles;
    document.head.appendChild(styleSheet);

    return () => {
      unsubMenus();
      unsubMaterials();
      unsubTransactions();
      document.head.removeChild(styleSheet);
    };
  }, [user]);

  // Derived Data (Best Sellers)
  const bestSellers = useMemo(() => {
    const counts = {};
    transactions.forEach(tx => {
      tx.items.forEach(item => {
        counts[item.menuId] = (counts[item.menuId] || 0) + item.qty;
      });
    });
    return Object.entries(counts)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 3)
      .map(entry => entry[0]);
  }, [transactions]);

  // Format Helpers
  const formatRp = (num) => 'Rp ' + (num || 0).toLocaleString('id-ID');
  const calculateMenuHpp = (recipe) => {
    if (!recipe || !recipe.length) return 0;
    return recipe.reduce((total, rItem) => {
      const mat = materials.find(m => m.id === rItem.materialId);
      return total + (mat ? (mat.costPerUnit * rItem.qty) : 0);
    }, 0);
  };

  // Handlers
  const handleLogin = (e) => {
    e.preventDefault();
    setLoginError('');
    if (loginRole === 'owner' && password === 'owner123') setRole('owner');
    else if (loginRole === 'admin' && password === 'admin123') setRole('admin');
    else if (loginRole === 'cashier') setRole('cashier');
    else setLoginError('Sandi salah!');
  };

  const logout = () => {
    setRole(null);
    setLoginRole('');
    setPassword('');
  };

  // --- Cart & Checkout Logic ---
  const addToCart = (menu) => {
    const existing = cart.find(item => item.id === menu.id);
    if (existing) {
      setCart(cart.map(item => item.id === menu.id ? { ...item, qty: item.qty + 1 } : item));
    } else {
      setCart([...cart, { ...menu, qty: 1, hpp: calculateMenuHpp(menu.recipe) }]);
    }
  };

  const updateCartQty = (id, delta) => {
    setCart(cart.map(item => {
      if (item.id === id) {
        const newQty = item.qty + delta;
        return newQty > 0 ? { ...item, qty: newQty } : null;
      }
      return item;
    }).filter(Boolean));
  };

  const cartTotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

  const processPayment = async () => {
    if (!user) return;
    const isCash = paymentMethod === 'cash';
    const paid = isCash ? parseInt(amountPaid || 0) : cartTotal;
    
    if (isCash && paid < cartTotal) {
      alert("Uang tidak cukup!");
      return;
    }

    const txHpp = cart.reduce((sum, item) => sum + (item.hpp * item.qty), 0);
    const txData = {
      timestamp: new Date().toISOString(),
      items: cart.map(i => ({ menuId: i.id, name: i.name, price: i.price, qty: i.qty, hpp: i.hpp })),
      totalAmount: cartTotal,
      totalHpp: txHpp,
      grossProfit: cartTotal - txHpp,
      paymentMethod,
      amountPaid: paid,
      change: isCash ? paid - cartTotal : 0,
      cashier: role
    };

    try {
      // 1. Save Transaction
      const docRef = await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'transactions'), txData);
      
      // 2. Deduct Materials Stock
      for (const cartItem of cart) {
        const menu = menus.find(m => m.id === cartItem.id);
        if (menu && menu.recipe) {
          for (const rItem of menu.recipe) {
            const mat = materials.find(m => m.id === rItem.materialId);
            if (mat) {
              const newStock = Math.max(0, mat.stock - (rItem.qty * cartItem.qty));
              await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'materials', mat.id), { stock: newStock });
            }
          }
        }
      }

      setReceiptData({ ...txData, id: docRef.id });
      setCart([]);
      setPaymentModal(false);
      setAmountPaid('');
    } catch (error) {
      console.error("Payment error:", error);
      alert("Gagal memproses pembayaran");
    }
  };

  const printReceipt = () => {
    window.print();
  };

  // --- Render Views ---
  if (!role) {
    return (
      <div className="min-h-screen bg-amber-50 flex items-center justify-center p-4">
        <div className="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md border border-amber-100">
          <div className="text-center mb-8">
            <Coffee className="w-16 h-16 text-amber-800 mx-auto mb-4" />
            <h1 className="text-3xl font-bold text-amber-900">IQ Coffee</h1>
            <p className="text-amber-600">Sistem Kasir & Manajemen</p>
          </div>
          <form onSubmit={handleLogin} className="space-y-6">
            <div>
              <label className="block text-sm font-medium text-amber-900 mb-2">Masuk Sebagai</label>
              <select 
                value={loginRole} 
                onChange={(e) => { setLoginRole(e.target.value); setLoginError(''); }}
                className="w-full p-3 border border-amber-200 rounded-lg focus:ring-amber-500 focus:border-amber-500"
                required
              >
                <option value="" disabled>Pilih Peran...</option>
                <option value="owner">Owner</option>
                <option value="admin">Admin</option>
                <option value="cashier">Kasir</option>
              </select>
            </div>
            {loginRole && loginRole !== 'cashier' && (
              <div>
                <label className="block text-sm font-medium text-amber-900 mb-2">Kata Sandi</label>
                <input 
                  type="password" 
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="w-full p-3 border border-amber-200 rounded-lg focus:ring-amber-500 focus:border-amber-500"
                  required
                />
              </div>
            )}
            {loginError && <p className="text-red-500 text-sm">{loginError}</p>}
            <button type="submit" className="w-full bg-amber-800 text-white p-3 rounded-lg font-bold hover:bg-amber-900 transition">
              Masuk
            </button>
          </form>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-screen bg-amber-50 overflow-hidden font-sans text-amber-900">
      
      {/* Sidebar */}
      <div className="w-20 lg:w-64 bg-amber-900 text-amber-50 flex flex-col no-print shadow-xl z-10">
        <div className="p-4 flex items-center justify-center lg:justify-start gap-3 border-b border-amber-800">
          <Coffee className="w-8 h-8 text-amber-400" />
          <span className="text-xl font-bold hidden lg:block tracking-wide">IQ Coffee</span>
        </div>
        
        <nav className="flex-1 py-6 flex flex-col gap-2 px-3">
          <SidebarBtn icon={<ShoppingCart/>} label="Kasir (POS)" active={activeTab==='pos'} onClick={() => setActiveTab('pos')} />
          {(role === 'owner' || role === 'admin') && (
            <SidebarBtn icon={<History/>} label="Riwayat" active={activeTab==='history'} onClick={() => setActiveTab('history')} />
          )}
          {role === 'owner' && (
            <>
              <SidebarBtn icon={<Package/>} label="Inventaris" active={activeTab==='inventory'} onClick={() => setActiveTab('inventory')} />
              <SidebarBtn icon={<Settings/>} label="Kelola Menu" active={activeTab==='menu'} onClick={() => setActiveTab('menu')} />
            </>
          )}
        </nav>
        
        <div className="p-4 border-t border-amber-800 text-center lg:text-left">
          <div className="flex items-center gap-2 mb-4 justify-center lg:justify-start text-amber-200">
            <UserCircle className="w-6 h-6" />
            <span className="hidden lg:block font-medium capitalize">{role}</span>
          </div>
          <button onClick={logout} className="w-full flex items-center justify-center lg:justify-start gap-2 text-amber-200 hover:text-white transition bg-amber-800 hover:bg-amber-700 p-2 rounded-lg">
            <LogOut className="w-5 h-5" />
            <span className="hidden lg:block">Keluar</span>
          </button>
        </div>
      </div>

      {/* Main Content Area */}
      <div className="flex-1 flex flex-col h-full overflow-hidden relative">
        
        {/* --- 1. POS VIEW --- */}
        {activeTab === 'pos' && (
          <div className="flex h-full w-full">
            {/* Menu Grid */}
            <div className="flex-1 p-6 overflow-y-auto">
              <h2 className="text-2xl font-bold mb-6">Pesan Menu</h2>
              <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                {menus.map(menu => {
                  const isBest = bestSellers.includes(menu.id);
                  return (
                    <div 
                      key={menu.id} 
                      onClick={() => addToCart(menu)}
                      className="bg-white rounded-xl shadow-sm hover:shadow-md cursor-pointer border border-amber-100 overflow-hidden transition transform hover:-translate-y-1 group"
                    >
                      <div className="h-32 bg-amber-200 relative">
                        {menu.image ? (
                           <img src={menu.image} alt={menu.name} className="w-full h-full object-cover" onError={(e) => e.target.style.display = 'none'} />
                        ) : (
                           <div className="w-full h-full flex items-center justify-center text-amber-700/50">Tidak ada gambar</div>
                        )}
                        {isBest && (
                          <div className="absolute top-2 left-2 bg-red-500 text-white text-xs px-2 py-1 rounded-full flex items-center gap-1 shadow-md">
                            <Star className="w-3 h-3 fill-current" /> Best Seller
                          </div>
                        )}
                        <div className="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                           <span className="bg-white text-amber-900 px-3 py-1 rounded-full font-semibold text-sm">Tambah</span>
                        </div>
                      </div>
                      <div className="p-4">
                        <p className="text-xs text-amber-500 font-semibold uppercase tracking-wider mb-1">{menu.category}</p>
                        <h3 className="font-bold text-lg mb-1 leading-tight">{menu.name}</h3>
                        <p className="text-amber-700 font-semibold">{formatRp(menu.price)}</p>
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>

            {/* Cart Sidebar */}
            <div className="w-80 bg-white border-l border-amber-200 flex flex-col shadow-lg z-10 no-print">
              <div className="p-4 border-b border-amber-100 bg-amber-50 flex items-center gap-2">
                <ShoppingCart className="text-amber-800" />
                <h3 className="font-bold text-lg text-amber-900">Pesanan Saat Ini</h3>
              </div>
              
              <div className="flex-1 overflow-y-auto p-4 space-y-4">
                {cart.length === 0 ? (
                  <div className="h-full flex flex-col items-center justify-center text-amber-400">
                    <Coffee className="w-12 h-12 mb-2 opacity-50" />
                    <p>Keranjang kosong</p>
                  </div>
                ) : (
                  cart.map(item => (
                    <div key={item.id} className="flex flex-col p-3 border border-amber-100 rounded-lg bg-amber-50/50">
                      <div className="flex justify-between items-start mb-2">
                        <span className="font-semibold line-clamp-2">{item.name}</span>
                        <span className="font-bold text-amber-700">{formatRp(item.price * item.qty)}</span>
                      </div>
                      <div className="flex items-center justify-between">
                        <span className="text-sm text-amber-600">{formatRp(item.price)}/pcs</span>
                        <div className="flex items-center gap-3 bg-white rounded-lg border border-amber-200 p-1">
                          <button onClick={() => updateCartQty(item.id, -1)} className="p-1 hover:bg-amber-100 rounded text-amber-700"><Minus className="w-4 h-4"/></button>
                          <span className="w-6 text-center font-bold">{item.qty}</span>
                          <button onClick={() => updateCartQty(item.id, 1)} className="p-1 hover:bg-amber-100 rounded text-amber-700"><Plus className="w-4 h-4"/></button>
                        </div>
                      </div>
                    </div>
                  ))
                )}
              </div>

              <div className="p-4 bg-amber-50 border-t border-amber-200">
                <div className="flex justify-between mb-4 items-center">
                  <span className="font-semibold text-amber-800">Total Pembayaran</span>
                  <span className="text-2xl font-bold text-amber-900">{formatRp(cartTotal)}</span>
                </div>
                <button 
                  disabled={cart.length === 0}
                  onClick={() => { setPaymentMethod('cash'); setAmountPaid(''); setPaymentModal(true); }}
                  className="w-full bg-amber-600 hover:bg-amber-700 disabled:bg-gray-300 text-white font-bold py-4 rounded-xl shadow-lg transition flex items-center justify-center gap-2"
                >
                  <Banknote className="w-6 h-6" /> Proses Pembayaran
                </button>
              </div>
            </div>
          </div>
        )}

        {/* --- 2. HISTORY VIEW --- */}
        {activeTab === 'history' && (
          <div className="p-6 overflow-y-auto h-full w-full">
            <h2 className="text-2xl font-bold mb-6">Riwayat Transaksi</h2>
            
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
              <div className="bg-white p-6 rounded-xl border border-amber-200 shadow-sm flex items-center gap-4">
                <div className="p-3 bg-green-100 text-green-700 rounded-lg"><TrendingUp className="w-6 h-6"/></div>
                <div>
                  <p className="text-sm text-amber-600 font-medium">Total Pendapatan</p>
                  <p className="text-2xl font-bold text-amber-900">{formatRp(transactions.reduce((s, t) => s + t.totalAmount, 0))}</p>
                </div>
              </div>
              <div className="bg-white p-6 rounded-xl border border-amber-200 shadow-sm flex items-center gap-4">
                <div className="p-3 bg-red-100 text-red-700 rounded-lg"><Activity className="w-6 h-6"/></div>
                <div>
                  <p className="text-sm text-amber-600 font-medium">Total HPP (Modal)</p>
                  <p className="text-2xl font-bold text-amber-900">{formatRp(transactions.reduce((s, t) => s + (t.totalHpp || 0), 0))}</p>
                </div>
              </div>
              <div className="bg-white p-6 rounded-xl border border-amber-200 shadow-sm flex items-center gap-4">
                <div className="p-3 bg-blue-100 text-blue-700 rounded-lg"><Banknote className="w-6 h-6"/></div>
                <div>
                  <p className="text-sm text-amber-600 font-medium">Laba Kotor</p>
                  <p className="text-2xl font-bold text-amber-900">{formatRp(transactions.reduce((s, t) => s + (t.grossProfit || 0), 0))}</p>
                </div>
              </div>
            </div>

            <div className="bg-white rounded-xl shadow-sm border border-amber-200 overflow-hidden">
              <table className="w-full text-left">
                <thead className="bg-amber-100 text-amber-900 border-b border-amber-200">
                  <tr>
                    <th className="p-4">Waktu</th>
                    <th className="p-4">Item</th>
                    <th className="p-4">Metode</th>
                    <th className="p-4 text-right">Total</th>
                    <th className="p-4 text-right">Laba</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-amber-100">
                  {transactions.map(tx => (
                    <tr key={tx.id} className="hover:bg-amber-50">
                      <td className="p-4 text-sm">{new Date(tx.timestamp).toLocaleString('id-ID')}</td>
                      <td className="p-4 text-sm">
                        {tx.items.map(i => `${i.qty}x ${i.name}`).join(', ')}
                      </td>
                      <td className="p-4 text-sm uppercase">{tx.paymentMethod}</td>
                      <td className="p-4 text-right font-bold text-amber-800">{formatRp(tx.totalAmount)}</td>
                      <td className="p-4 text-right text-green-600 font-medium">{formatRp(tx.grossProfit)}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        )}

        {/* --- 3. INVENTORY VIEW (Owner) --- */}
        {activeTab === 'inventory' && (
          <div className="p-6 overflow-y-auto h-full w-full">
             <div className="flex justify-between items-center mb-6">
              <h2 className="text-2xl font-bold">Inventaris Bahan Baku</h2>
              <button 
                onClick={() => { setCurrentMaterial({ name: '', unit: 'gram', costPerUnit: 0, stock: 0 }); setIsEditingMaterial(true); }}
                className="bg-amber-800 text-white px-4 py-2 rounded-lg hover:bg-amber-900 transition flex items-center gap-2"
              >
                <Plus className="w-4 h-4" /> Tambah Bahan
              </button>
            </div>

            <div className="bg-white rounded-xl shadow-sm border border-amber-200 overflow-hidden">
              <table className="w-full text-left">
                <thead className="bg-amber-100 text-amber-900 border-b border-amber-200">
                  <tr>
                    <th className="p-4">Nama Bahan</th>
                    <th className="p-4 text-right">Sisa Stok</th>
                    <th className="p-4">Satuan</th>
                    <th className="p-4 text-right">Harga Modal / Satuan</th>
                    <th className="p-4 text-center">Aksi</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-amber-100">
                  {materials.map(mat => (
                    <tr key={mat.id} className="hover:bg-amber-50">
                      <td className="p-4 font-semibold">{mat.name}</td>
                      <td className="p-4 text-right">
                        <span className={`px-2 py-1 rounded font-bold ${mat.stock < 100 ? 'bg-red-100 text-red-700' : 'text-amber-800'}`}>
                          {mat.stock}
                        </span>
                      </td>
                      <td className="p-4">{mat.unit}</td>
                      <td className="p-4 text-right text-amber-600">{formatRp(mat.costPerUnit)}</td>
                      <td className="p-4 flex justify-center gap-2">
                        <button onClick={() => { setCurrentMaterial(mat); setIsEditingMaterial(true); }} className="p-2 bg-amber-100 text-amber-800 rounded hover:bg-amber-200"><Settings className="w-4 h-4"/></button>
                        <button onClick={async () => { if(confirm('Hapus bahan ini?')) await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'materials', mat.id)); }} className="p-2 bg-red-100 text-red-600 rounded hover:bg-red-200"><Trash2 className="w-4 h-4"/></button>
                      </td>
                    </tr>
                  ))}
                  {materials.length === 0 && <tr><td colSpan="5" className="p-6 text-center text-amber-500">Belum ada bahan baku.</td></tr>}
                </tbody>
              </table>
            </div>
          </div>
        )}

        {/* --- 4. MENU MANAGEMENT VIEW (Owner) --- */}
        {activeTab === 'menu' && (
          <div className="p-6 overflow-y-auto h-full w-full">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-2xl font-bold">Kelola Menu & Resep</h2>
              <button 
                onClick={() => { setCurrentMenu({ name: '', category: 'Kopi', price: 0, image: '', recipe: [] }); setIsEditingMenu(true); }}
                className="bg-amber-800 text-white px-4 py-2 rounded-lg hover:bg-amber-900 transition flex items-center gap-2"
              >
                <Plus className="w-4 h-4" /> Tambah Menu
              </button>
            </div>

            <div className="bg-white rounded-xl shadow-sm border border-amber-200 overflow-hidden">
              <table className="w-full text-left">
                <thead className="bg-amber-100 text-amber-900 border-b border-amber-200">
                  <tr>
                    <th className="p-4">Menu</th>
                    <th className="p-4">Kategori</th>
                    <th className="p-4 text-right">Harga Jual</th>
                    <th className="p-4 text-right">HPP</th>
                    <th className="p-4 text-right">Margin</th>
                    <th className="p-4 text-center">Aksi</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-amber-100">
                  {menus.map(menu => {
                    const hpp = calculateMenuHpp(menu.recipe);
                    const margin = menu.price > 0 ? ((menu.price - hpp) / menu.price * 100).toFixed(1) : 0;
                    return (
                      <tr key={menu.id} className="hover:bg-amber-50">
                        <td className="p-4 flex items-center gap-3">
                          {menu.image ? <img src={menu.image} alt="" className="w-10 h-10 rounded-lg object-cover" /> : <div className="w-10 h-10 bg-amber-200 rounded-lg"></div>}
                          <span className="font-semibold">{menu.name}</span>
                        </td>
                        <td className="p-4">{menu.category}</td>
                        <td className="p-4 text-right font-bold text-amber-900">{formatRp(menu.price)}</td>
                        <td className="p-4 text-right text-red-600">{formatRp(hpp)}</td>
                        <td className="p-4 text-right text-green-600 font-bold">{margin}%</td>
                        <td className="p-4 flex justify-center gap-2">
                          <button onClick={() => { setCurrentMenu(menu); setIsEditingMenu(true); }} className="p-2 bg-amber-100 text-amber-800 rounded hover:bg-amber-200"><Settings className="w-4 h-4"/></button>
                          <button onClick={async () => { if(confirm('Hapus menu ini?')) await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'menus', menu.id)); }} className="p-2 bg-red-100 text-red-600 rounded hover:bg-red-200"><Trash2 className="w-4 h-4"/></button>
                        </td>
                      </tr>
                    )
                  })}
                  {menus.length === 0 && <tr><td colSpan="6" className="p-6 text-center text-amber-500">Belum ada menu.</td></tr>}
                </tbody>
              </table>
            </div>
          </div>
        )}

      </div>

      {/* --- MODALS --- */}

      {/* Payment Modal */}
      {paymentModal && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl shadow-2xl w-full max-w-lg overflow-hidden flex flex-col">
            <div className="p-6 bg-amber-50 flex justify-between items-center border-b border-amber-200">
              <h2 className="text-xl font-bold">Pembayaran</h2>
              <button onClick={() => setPaymentModal(false)} className="text-amber-500 hover:text-amber-800"><X/></button>
            </div>
            
            <div className="p-6">
              <div className="text-center mb-6">
                <p className="text-sm text-gray-500 mb-1">Total Tagihan</p>
                <h1 className="text-4xl font-extrabold text-amber-900">{formatRp(cartTotal)}</h1>
              </div>

              <div className="flex border rounded-lg overflow-hidden mb-6">
                <button 
                  className={`flex-1 py-3 font-semibold flex items-center justify-center gap-2 ${paymentMethod === 'cash' ? 'bg-amber-800 text-white' : 'bg-gray-50 text-gray-600'}`}
                  onClick={() => setPaymentMethod('cash')}
                >
                  <Banknote className="w-5 h-5"/> Tunai
                </button>
                <button 
                  className={`flex-1 py-3 font-semibold flex items-center justify-center gap-2 ${paymentMethod === 'qris' ? 'bg-amber-800 text-white' : 'bg-gray-50 text-gray-600'}`}
                  onClick={() => setPaymentMethod('qris')}
                >
                  <QrCode className="w-5 h-5"/> QRIS
                </button>
              </div>

              {paymentMethod === 'cash' && (
                <div className="space-y-4">
                  <div>
                    <label className="text-sm font-medium text-gray-700 block mb-2">Nominal Uang Diterima</label>
                    <input 
                      type="number" 
                      value={amountPaid} 
                      onChange={(e) => setAmountPaid(e.target.value)}
                      className="w-full p-4 text-2xl font-bold border rounded-lg text-right focus:ring-amber-500 focus:border-amber-500"
                      placeholder="0"
                    />
                  </div>
                  <div className="grid grid-cols-3 gap-2">
                    <button onClick={() => setAmountPaid(cartTotal)} className="p-2 bg-amber-100 text-amber-800 rounded font-semibold text-sm hover:bg-amber-200">Uang Pas</button>
                    <button onClick={() => setAmountPaid(50000)} className="p-2 bg-amber-100 text-amber-800 rounded font-semibold text-sm hover:bg-amber-200">50.000</button>
                    <button onClick={() => setAmountPaid(100000)} className="p-2 bg-amber-100 text-amber-800 rounded font-semibold text-sm hover:bg-amber-200">100.000</button>
                  </div>
                  {amountPaid && parseInt(amountPaid) >= cartTotal && (
                    <div className="p-4 bg-green-50 text-green-800 rounded-lg flex justify-between items-center">
                      <span className="font-semibold">Kembalian:</span>
                      <span className="text-xl font-bold">{formatRp(parseInt(amountPaid) - cartTotal)}</span>
                    </div>
                  )}
                </div>
              )}

              {paymentMethod === 'qris' && (
                <div className="flex flex-col items-center justify-center py-4">
                  <div className="w-48 h-48 bg-gray-100 rounded-xl border-2 border-dashed border-gray-300 flex items-center justify-center mb-4 relative overflow-hidden">
                     {/* Dummy QR Code UI */}
                     <QrCode className="w-24 h-24 text-gray-400" />
                     <div className="absolute inset-0 bg-gradient-to-t from-black/10 to-transparent"></div>
                  </div>
                  <p className="text-center text-sm text-gray-600">Scan QR Code menggunakan<br/>aplikasi m-Banking atau E-Wallet.</p>
                </div>
              )}
            </div>

            <div className="p-6 bg-gray-50 border-t flex gap-3">
              <button 
                onClick={processPayment}
                disabled={paymentMethod === 'cash' && (!amountPaid || parseInt(amountPaid) < cartTotal)}
                className="w-full bg-green-600 hover:bg-green-700 disabled:bg-gray-300 text-white font-bold py-4 rounded-xl shadow-md transition flex items-center justify-center gap-2"
              >
                <Check className="w-6 h-6" /> Selesaikan Pembayaran
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Receipt Modal */}
      {receiptData && (
        <div className="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl shadow-2xl w-full max-w-sm overflow-hidden flex flex-col max-h-[90vh]">
            <div className="p-4 bg-amber-50 flex justify-between items-center border-b border-amber-200 no-print">
              <h2 className="text-lg font-bold">Cetak Struk</h2>
              <button onClick={() => setReceiptData(null)} className="text-amber-500 hover:text-amber-800"><X/></button>
            </div>
            
            {/* Printable Area */}
            <div id="printable-receipt" className="p-6 bg-white overflow-y-auto text-black font-mono text-sm leading-tight flex-1">
              <div className="text-center mb-4 border-b-2 border-dashed border-gray-300 pb-4">
                <h2 className="text-xl font-bold mb-1">IQ COFFEE</h2>
                <p className="text-xs">Jl. Kenangan Manis No. 99<br/>Kota Kopi, Indonesia</p>
              </div>
              
              <div className="mb-4 text-xs">
                <div className="flex justify-between"><span>No:</span> <span>{receiptData.id.slice(0,8).toUpperCase()}</span></div>
                <div className="flex justify-between"><span>Tgl:</span> <span>{new Date(receiptData.timestamp).toLocaleString('id-ID')}</span></div>
                <div className="flex justify-between"><span>Kasir:</span> <span className="capitalize">{receiptData.cashier}</span></div>
              </div>

              <div className="border-b-2 border-dashed border-gray-300 pb-2 mb-2">
                {receiptData.items.map((item, idx) => (
                  <div key={idx} className="mb-2">
                    <div className="font-semibold">{item.name}</div>
                    <div className="flex justify-between text-xs">
                      <span>{item.qty} x {item.price.toLocaleString('id-ID')}</span>
                      <span>{(item.qty * item.price).toLocaleString('id-ID')}</span>
                    </div>
                  </div>
                ))}
              </div>

              <div className="mb-4">
                <div className="flex justify-between font-bold text-base mt-2">
                  <span>TOTAL</span>
                  <span>{formatRp(receiptData.totalAmount)}</span>
                </div>
                <div className="flex justify-between text-xs mt-1">
                  <span>Bayar ({receiptData.paymentMethod.toUpperCase()})</span>
                  <span>{formatRp(receiptData.amountPaid)}</span>
                </div>
                {receiptData.paymentMethod === 'cash' && (
                  <div className="flex justify-between text-xs mt-1">
                    <span>Kembali</span>
                    <span>{formatRp(receiptData.change)}</span>
                  </div>
                )}
              </div>

              <div className="text-center mt-6 text-xs border-t-2 border-dashed border-gray-300 pt-4">
                <p>Terima Kasih Atas Kunjungan Anda!</p>
                <p className="mt-1">WiFi: iqcoffee / Pass: kopienak123</p>
              </div>
            </div>

            <div className="p-4 bg-gray-50 border-t flex gap-3 no-print">
              <button 
                onClick={printReceipt}
                className="flex-1 bg-amber-800 hover:bg-amber-900 text-white font-bold py-3 rounded-lg shadow-md transition flex items-center justify-center gap-2"
              >
                <Printer className="w-5 h-5" /> Cetak (Thermal)
              </button>
              <button 
                onClick={() => setReceiptData(null)}
                className="flex-1 bg-gray-200 hover:bg-gray-300 text-gray-800 font-bold py-3 rounded-lg transition"
              >
                Tutup
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Material Form Modal (Owner) */}
      {isEditingMaterial && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl shadow-xl w-full max-w-md">
            <div className="p-4 border-b flex justify-between items-center">
              <h2 className="font-bold text-lg">{currentMaterial.id ? 'Edit Bahan Baku' : 'Tambah Bahan Baku'}</h2>
              <button onClick={() => setIsEditingMaterial(false)}><X/></button>
            </div>
            <form onSubmit={async (e) => {
              e.preventDefault();
              const payload = { ...currentMaterial, stock: Number(currentMaterial.stock), costPerUnit: Number(currentMaterial.costPerUnit) };
              if (currentMaterial.id) await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'materials', currentMaterial.id), payload);
              else await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'materials'), payload);
              setIsEditingMaterial(false);
            }} className="p-4 space-y-4">
              <div><label className="block text-sm font-medium mb-1">Nama Bahan</label><input type="text" required className="w-full border p-2 rounded" value={currentMaterial.name} onChange={e => setCurrentMaterial({...currentMaterial, name: e.target.value})} /></div>
              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="block text-sm font-medium mb-1">Satuan</label>
                  <select className="w-full border p-2 rounded" value={currentMaterial.unit} onChange={e => setCurrentMaterial({...currentMaterial, unit: e.target.value})}>
                    <option value="gram">Gram (g)</option>
                    <option value="ml">Mililiter (ml)</option>
                    <option value="pcs">Pieces (pcs)</option>
                  </select>
                </div>
                <div><label className="block text-sm font-medium mb-1">Stok Saat Ini</label><input type="number" required className="w-full border p-2 rounded" value={currentMaterial.stock} onChange={e => setCurrentMaterial({...currentMaterial, stock: e.target.value})} /></div>
              </div>
              <div><label className="block text-sm font-medium mb-1">Harga Beli/Modal per Satuan (Rp)</label><input type="number" required className="w-full border p-2 rounded" value={currentMaterial.costPerUnit} onChange={e => setCurrentMaterial({...currentMaterial, costPerUnit: e.target.value})} /></div>
              <button type="submit" className="w-full bg-amber-800 text-white p-3 rounded-lg font-bold">Simpan Bahan</button>
            </form>
          </div>
        </div>
      )}

      {/* Menu Form Modal (Owner) */}
      {isEditingMenu && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl shadow-xl w-full max-w-2xl max-h-[90vh] overflow-hidden flex flex-col">
            <div className="p-4 border-b flex justify-between items-center bg-amber-50">
              <h2 className="font-bold text-lg">{currentMenu.id ? 'Edit Menu' : 'Tambah Menu'}</h2>
              <button onClick={() => setIsEditingMenu(false)}><X/></button>
            </div>
            
            <div className="p-6 overflow-y-auto flex-1">
              <div className="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                <div className="space-y-4">
                  <div><label className="block text-sm font-medium mb-1">Nama Menu</label><input type="text" required className="w-full border p-2 rounded" value={currentMenu.name} onChange={e => setCurrentMenu({...currentMenu, name: e.target.value})} /></div>
                  <div>
                    <label className="block text-sm font-medium mb-1">Kategori</label>
                    <select className="w-full border p-2 rounded" value={currentMenu.category} onChange={e => setCurrentMenu({...currentMenu, category: e.target.value})}>
                      <option value="Kopi">Kopi</option>
                      <option value="Non-Kopi">Non-Kopi</option>
                      <option value="Makanan">Makanan</option>
                      <option value="Snack">Snack</option>
                    </select>
                  </div>
                  <div><label className="block text-sm font-medium mb-1">Harga Jual (Rp)</label><input type="number" required className="w-full border p-2 rounded" value={currentMenu.price} onChange={e => setCurrentMenu({...currentMenu, price: e.target.value})} /></div>
                  <div><label className="block text-sm font-medium mb-1">URL Gambar (Opsional)</label><input type="text" className="w-full border p-2 rounded" value={currentMenu.image} onChange={e => setCurrentMenu({...currentMenu, image: e.target.value})} placeholder="https://..." /></div>
                </div>
                
                {/* Recipe Builder */}
                <div className="border border-amber-200 rounded-lg p-4 bg-amber-50/30">
                  <h3 className="font-bold mb-3 flex items-center gap-2"><Package className="w-4 h-4"/> Resep Bahan Baku</h3>
                  
                  <div className="space-y-2 mb-4 max-h-40 overflow-y-auto">
                    {currentMenu.recipe.map((rItem, idx) => {
                      const mat = materials.find(m => m.id === rItem.materialId);
                      return (
                        <div key={idx} className="flex items-center gap-2 bg-white p-2 border rounded">
                           <span className="flex-1 text-sm truncate">{mat ? mat.name : 'Unknown'}</span>
                           <input type="number" className="w-16 border rounded p-1 text-center text-sm" value={rItem.qty} onChange={(e) => {
                             const newR = [...currentMenu.recipe];
                             newR[idx].qty = Number(e.target.value);
                             setCurrentMenu({...currentMenu, recipe: newR});
                           }} />
                           <span className="text-xs text-gray-500 w-8">{mat ? mat.unit : ''}</span>
                           <button onClick={() => {
                              setCurrentMenu({...currentMenu, recipe: currentMenu.recipe.filter((_, i) => i !== idx)});
                           }} className="text-red-500 p-1"><X className="w-4 h-4"/></button>
                        </div>
                      )
                    })}
                  </div>

                  <div className="flex gap-2">
                    <select id="matSelect" className="flex-1 border p-2 rounded text-sm">
                      <option value="">Pilih Bahan...</option>
                      {materials.map(m => <option key={m.id} value={m.id}>{m.name} ({m.unit})</option>)}
                    </select>
                    <button onClick={() => {
                       const sel = document.getElementById('matSelect');
                       if(!sel.value) return;
                       if(currentMenu.recipe.find(r => r.materialId === sel.value)) return alert('Bahan sudah ada di resep');
                       setCurrentMenu({...currentMenu, recipe: [...currentMenu.recipe, { materialId: sel.value, qty: 1 }]});
                    }} className="bg-amber-600 text-white px-3 rounded text-sm font-bold">+</button>
                  </div>

                  <div className="mt-6 pt-4 border-t border-amber-200">
                    <div className="flex justify-between text-sm mb-1">
                      <span>Total HPP (Modal):</span>
                      <span className="font-bold text-red-600">{formatRp(calculateMenuHpp(currentMenu.recipe))}</span>
                    </div>
                    <div className="flex justify-between text-sm">
                      <span>Proyeksi Laba/Pcs:</span>
                      <span className="font-bold text-green-600">
                        {formatRp(Number(currentMenu.price) - calculateMenuHpp(currentMenu.recipe))}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div className="p-4 border-t bg-gray-50 flex justify-end gap-3">
               <button onClick={() => setIsEditingMenu(false)} className="px-6 py-2 text-gray-600 font-bold">Batal</button>
               <button onClick={async () => {
                  const payload = { ...currentMenu, price: Number(currentMenu.price) };
                  if (currentMenu.id) await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'menus', currentMenu.id), payload);
                  else await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'menus'), payload);
                  setIsEditingMenu(false);
               }} className="px-6 py-2 bg-amber-800 text-white rounded-lg font-bold">Simpan Menu</button>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}

// Helper Component for Sidebar
function SidebarBtn({ icon, label, active, onClick }) {
  return (
    <button 
      onClick={onClick}
      className={`w-full flex items-center justify-center lg:justify-start gap-3 p-3 rounded-xl transition ${
        active 
          ? 'bg-amber-800 text-white shadow-inner' 
          : 'text-amber-200 hover:bg-amber-800/50 hover:text-white'
      }`}
    >
      {icon}
      <span className="hidden lg:block font-medium">{label}</span>
    </button>
  );
}