# NERVE
import React, { useState, useEffect } from 'react';
import { User, Eye, Play, Zap, MessageCircle, Users, Trophy, LogIn, UserPlus, X, Send, Heart } from 'lucide-react';

const App = () => {
  const [currentView, setCurrentView] = useState('home'); // 'home', 'login', 'signup', 'player', 'watcher'
  const [currentUser, setCurrentUser] = useState(null);
  const [dareInput, setDareInput] = useState('');
  const [activeDare, setActiveDare] = useState(null);
  const [dareHistory, setDareHistory] = useState([]);
  const [watcherCount, setWatcherCount] = useState(12);
  const [playerCount, setPlayerCount] = useState(3);

  // Mock authentication
  const handleLogin = (email, password) => {
    // In a real app, this would validate credentials
    setCurrentUser({ id: 1, name: 'Alex Johnson', email });
    setCurrentView('home');
  };

  const handleSignup = (name, email, password) => {
    // In a real app, this would create a new account
    setCurrentUser({ id: 2, name, email });
    setCurrentView('home');
  };

  const handleLogout = () => {
    setCurrentUser(null);
    setCurrentView('home');
  };

  const handleDareSubmit = () => {
    if (dareInput.trim() === '') return;
    
    const newDare = {
      id: Date.now(),
      text: dareInput,
      watcher: currentUser?.name || 'Anonymous',
      timestamp: new Date().toLocaleTimeString(),
      likes: Math.floor(Math.random() * 10) + 1
    };
    
    setActiveDare(newDare);
    setDareHistory(prev => [newDare, ...prev.slice(0, 4)]);
    setDareInput('');
  };

  const acceptDare = () => {
    setActiveDare(null);
    setPlayerCount(prev => prev + 1);
  };

  const rejectDare = () => {
    setActiveDare(null);
  };

  // Mock data for dare history
  useEffect(() => {
    if (dareHistory.length === 0) {
      setDareHistory([
        { id: 1, text: "Sing a song in public", watcher: "Sarah", timestamp: "10:30 AM", likes: 7 },
        { id: 2, text: "Do 10 push-ups right now", watcher: "Mike", timestamp: "9:45 AM", likes: 5 },
        { id: 3, text: "Compliment a stranger", watcher: "Emma", timestamp: "8:20 AM", likes: 12 },
        { id: 4, text: "Post a funny selfie", watcher: "David", timestamp: "7:15 AM", likes: 3 },
        { id: 5, text: "Call your mom and tell her you love her", watcher: "Anonymous", timestamp: "6:50 AM", likes: 9 }
      ]);
    }
  }, []);

  // Home view component
  const HomeView = () => (
    <div className="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 flex flex-col items-center justify-center p-4">
      <div className="max-w-4xl w-full text-center">
        <div className="mb-12">
          <h1 className="text-6xl md:text-7xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-yellow-400 via-red-500 to-pink-500 mb-4">
            NERVE
          </h1>
          <p className="text-xl text-gray-200 max-w-2xl mx-auto">
            The ultimate dare platform where watchers challenge players to step outside their comfort zone
          </p>
        </div>
        
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8 mb-16">
          <div 
            className="bg-white/10 backdrop-blur-lg rounded-2xl p-8 border border-white/20 hover:bg-white/20 transition-all duration-300 cursor-pointer transform hover:scale-105"
            onClick={() => setCurrentView('player')}
          >
            <div className="flex flex-col items-center">
              <div className="bg-red-500/20 p-4 rounded-full mb-4">
                <Play className="text-red-400 w-12 h-12" />
              </div>
              <h2 className="text-2xl font-bold text-white mb-2">I'm a Player</h2>
              <p className="text-gray-200 mb-4">Accept dares and prove your courage</p>
              <div className="flex items-center text-yellow-400">
                <Users className="w-5 h-5 mr-1" />
                <span>{playerCount} players online</span>
              </div>
            </div>
          </div>
          
          <div 
            className="bg-white/10 backdrop-blur-lg rounded-2xl p-8 border border-white/20 hover:bg-white/20 transition-all duration-300 cursor-pointer transform hover:scale-105"
            onClick={() => setCurrentView('watcher')}
          >
            <div className="flex flex-col items-center">
              <div className="bg-blue-500/20 p-4 rounded-full mb-4">
                <Eye className="text-blue-400 w-12 h-12" />
              </div>
              <h2 className="text-2xl font-bold text-white mb-2">I'm a Watcher</h2>
              <p className="text-gray-200 mb-4">Challenge players with daring tasks</p>
              <div className="flex items-center text-yellow-400">
                <Eye className="w-5 h-5 mr-1" />
                <span>{watcherCount} watchers online</span>
              </div>
            </div>
          </div>
        </div>
        
        <div className="bg-black/30 backdrop-blur-sm rounded-xl p-6 border border-white/10 max-w-2xl mx-auto">
          <h3 className="text-xl font-bold text-white mb-4 flex items-center justify-center">
            <Trophy className="w-6 h-6 mr-2 text-yellow-400" />
            Recent Dares
          </h3>
          <div className="space-y-3 max-h-60 overflow-y-auto">
            {dareHistory.map(dare => (
              <div key={dare.id} className="bg-white/5 p-3 rounded-lg border border-white/10">
                <p className="text-gray-200">"{dare.text}"</p>
                <div className="flex justify-between text-xs text-gray-400 mt-2">
                  <span>by {dare.watcher}</span>
                  <span>{dare.timestamp}</span>
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );

  // Login form component
  const LoginForm = () => {
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    
    const handleSubmit = (e) => {
      e.preventDefault();
      handleLogin(email, password);
    };
    
    return (
      <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black flex items-center justify-center p-4">
        <div className="bg-gray-800 rounded-2xl shadow-2xl w-full max-w-md p-8">
          <div className="text-center mb-8">
            <div className="mx-auto bg-gradient-to-r from-purple-600 to-indigo-600 w-16 h-16 rounded-full flex items-center justify-center mb-4">
              <Zap className="text-white w-8 h-8" />
            </div>
            <h2 className="text-3xl font-bold text-white">Welcome Back</h2>
            <p className="text-gray-400 mt-2">Sign in to your NERVE account</p>
          </div>
          
          <form onSubmit={handleSubmit}>
            <div className="mb-5">
              <label className="block text-gray-300 mb-2" htmlFor="email">Email</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <User className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="email"
                  type="email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                  placeholder="you@example.com"
                  required
                />
              </div>
            </div>
            
            <div className="mb-6">
              <label className="block text-gray-300 mb-2" htmlFor="password">Password</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <LogIn className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="password"
                  type="password"
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                  placeholder="••••••••"
                  required
                />
              </div>
            </div>
            
            <button
              type="submit"
              className="w-full bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 text-white font-bold py-3 px-4 rounded-lg transition duration-300 transform hover:scale-[1.02]"
            >
              Sign In
            </button>
          </form>
          
          <div className="mt-6 text-center">
            <p className="text-gray-400">
              Don't have an account?{' '}
              <button 
                onClick={() => setCurrentView('signup')}
                className="text-purple-400 hover:text-purple-300 font-medium"
              >
                Sign up
              </button>
            </p>
          </div>
        </div>
      </div>
    );
  };

  // Signup form component
  const SignupForm = () => {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const [confirmPassword, setConfirmPassword] = useState('');
    
    const handleSubmit = (e) => {
      e.preventDefault();
      if (password !== confirmPassword) {
        alert("Passwords don't match!");
        return;
      }
      handleSignup(name, email, password);
    };
    
    return (
      <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black flex items-center justify-center p-4">
        <div className="bg-gray-800 rounded-2xl shadow-2xl w-full max-w-md p-8">
          <div className="text-center mb-8">
            <div className="mx-auto bg-gradient-to-r from-green-500 to-teal-500 w-16 h-16 rounded-full flex items-center justify-center mb-4">
              <UserPlus className="text-white w-8 h-8" />
            </div>
            <h2 className="text-3xl font-bold text-white">Join NERVE</h2>
            <p className="text-gray-400 mt-2">Create your account to start daring</p>
          </div>
          
          <form onSubmit={handleSubmit}>
            <div className="mb-5">
              <label className="block text-gray-300 mb-2" htmlFor="name">Full Name</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <User className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="name"
                  type="text"
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-green-500 focus:border-transparent"
                  placeholder="John Doe"
                  required
                />
              </div>
            </div>
            
            <div className="mb-5">
              <label className="block text-gray-300 mb-2" htmlFor="email">Email</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <User className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="email"
                  type="email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-green-500 focus:border-transparent"
                  placeholder="you@example.com"
                  required
                />
              </div>
            </div>
            
            <div className="mb-5">
              <label className="block text-gray-300 mb-2" htmlFor="password">Password</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <LogIn className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="password"
                  type="password"
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-green-500 focus:border-transparent"
                  placeholder="••••••••"
                  required
                />
              </div>
            </div>
            
            <div className="mb-6">
              <label className="block text-gray-300 mb-2" htmlFor="confirmPassword">Confirm Password</label>
              <div className="relative">
                <div className="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
                  <LogIn className="text-gray-400 w-5 h-5" />
                </div>
                <input
                  id="confirmPassword"
                  type="password"
                  value={confirmPassword}
                  onChange={(e) => setConfirmPassword(e.target.value)}
                  className="w-full bg-gray-700 border border-gray-600 text-white rounded-lg pl-10 p-3 focus:ring-2 focus:ring-green-500 focus:border-transparent"
                  placeholder="••••••••"
                  required
                />
              </div>
            </div>
            
            <button
              type="submit"
              className="w-full bg-gradient-to-r from-green-500 to-teal-500 hover:from-green-600 hover:to-teal-600 text-white font-bold py-3 px-4 rounded-lg transition duration-300 transform hover:scale-[1.02]"
            >
              Create Account
            </button>
          </form>
          
          <div className="mt-6 text-center">
            <p className="text-gray-400">
              Already have an account?{' '}
              <button 
                onClick={() => setCurrentView('login')}
                className="text-green-400 hover:text-green-300 font-medium"
              >
                Sign in
              </button>
            </p>
          </div>
        </div>
      </div>
    );
  };

  // Player view component
  const PlayerView = () => (
    <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black text-white p-4">
      <div className="max-w-4xl mx-auto">
        <header className="flex justify-between items-center mb-8 py-4">
          <h1 className="text-3xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-red-500 to-yellow-500">
            NERVE
          </h1>
          <div className="flex items-center space-x-4">
            {currentUser ? (
              <>
                <div className="flex items-center bg-gray-800 px-4 py-2 rounded-full">
                  <User className="w-5 h-5 mr-2 text-purple-400" />
                  <span>{currentUser.name}</span>
                </div>
                <button 
                  onClick={handleLogout}
                  className="bg-gray-800 hover:bg-gray-700 px-4 py-2 rounded-full transition"
                >
                  Logout
                </button>
              </>
            ) : (
              <button 
                onClick={() => setCurrentView('login')}
                className="bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 px-4 py-2 rounded-full transition"
              >
                Sign In
              </button>
            )}
          </div>
        </header>
        
        <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 mb-8 border border-gray-700">
          <div className="flex items-center justify-between mb-4">
            <h2 className="text-2xl font-bold">Active Dare</h2>
            <div className="flex items-center text-yellow-400">
              <Users className="w-5 h-5 mr-1" />
              <span>{playerCount} players</span>
            </div>
          </div>
          
          {activeDare ? (
            <div className="bg-gradient-to-r from-red-900/50 to-yellow-900/30 border border-red-700/50 rounded-xl p-6">
              <div className="flex justify-between items-start mb-4">
                <div>
                  <p className="text-xl font-bold mb-2">"{activeDare.text}"</p>
                  <p className="text-gray-300">Dared by: {activeDare.watcher}</p>
                </div>
                <div className="flex items-center text-red-400">
                  <Heart className="w-5 h-5 mr-1" />
                  <span>{activeDare.likes}</span>
                </div>
              </div>
              
              <div className="flex space-x-4 mt-6">
                <button 
                  onClick={acceptDare}
                  className="bg-gradient-to-r from-green-600 to-emerald-600 hover:from-green-700 hover:to-emerald-700 text-white font-bold py-2 px-6 rounded-full transition flex-1"
                >
                  Accept Dare
                </button>
                <button 
                  onClick={rejectDare}
                  className="bg-gradient-to-r from-gray-700 to-gray-800 hover:from-gray-600 hover:to-gray-700 text-white font-bold py-2 px-6 rounded-full transition flex-1"
                >
                  Reject
                </button>
              </div>
            </div>
          ) : (
            <div className="text-center py-12">
              <Play className="w-16 h-16 mx-auto text-gray-600 mb-4" />
              <p className="text-gray-400">No active dare at the moment</p>
              <p className="text-gray-500 text-sm mt-2">Watchers will dare you soon!</p>
            </div>
          )}
        </div>
        
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 border border-gray-700">
            <h3 className="text-xl font-bold mb-4 flex items-center">
              <MessageCircle className="w-5 h-5 mr-2 text-blue-400" />
              Recent Dares
            </h3>
            <div className="space-y-4 max-h-96 overflow-y-auto">
              {dareHistory.map(dare => (
                <div key={dare.id} className="bg-gray-700/50 p-4 rounded-lg border border-gray-600">
                  <p className="text-gray-200">"{dare.text}"</p>
                  <div className="flex justify-between text-xs text-gray-400 mt-2">
                    <span>by {dare.watcher}</span>
                    <span>{dare.timestamp}</span>
                  </div>
                </div>
              ))}
            </div>
          </div>
          
          <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 border border-gray-700">
            <h3 className="text-xl font-bold mb-4">How to Play</h3>
            <ul className="space-y-3 text-gray-300">
              <li className="flex items-start">
                <div className="bg-red-500/20 p-1 rounded-full mr-3 mt-1">
                  <Zap className="w-4 h-4 text-red-400" />
                </div>
                <span>Watchers submit dares for players to complete</span>
              </li>
              <li className="flex items-start">
                <div className="bg-blue-500/20 p-1 rounded-full mr-3 mt-1">
                  <Eye className="w-4 h-4 text-blue-400" />
                </div>
                <span>Players can accept or reject dares</span>
              </li>
              <li className="flex items-start">
                <div className="bg-green-500/20 p-1 rounded-full mr-3 mt-1">
                  <Trophy className="w-4 h-4 text-green-400" />
                </div>
                <span>Complete dares to earn points and recognition</span>
              </li>
              <li className="flex items-start">
                <div className="bg-purple-500/20 p-1 rounded-full mr-3 mt-1">
                  <Users className="w-4 h-4 text-purple-400" />
                </div>
                <span>Join the community of thrill-seekers</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  );

  // Watcher view component
  const WatcherView = () => (
    <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black text-white p-4">
      <div className="max-w-4xl mx-auto">
        <header className="flex justify-between items-center mb-8 py-4">
          <h1 className="text-3xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-blue-500 to-purple-500">
            NERVE
          </h1>
          <div className="flex items-center space-x-4">
            {currentUser ? (
              <>
                <div className="flex items-center bg-gray-800 px-4 py-2 rounded-full">
                  <User className="w-5 h-5 mr-2 text-purple-400" />
                  <span>{currentUser.name}</span>
                </div>
                <button 
                  onClick={handleLogout}
                  className="bg-gray-800 hover:bg-gray-700 px-4 py-2 rounded-full transition"
                >
                  Logout
                </button>
              </>
            ) : (
              <button 
                onClick={() => setCurrentView('login')}
                className="bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 px-4 py-2 rounded-full transition"
              >
                Sign In
              </button>
            )}
          </div>
        </header>
        
        <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 mb-8 border border-gray-700">
          <h2 className="text-2xl font-bold mb-4">Dare a Player</h2>
          <p className="text-gray-400 mb-6">Submit a dare for players to complete. Be creative but respectful!</p>
          
          <div className="flex">
            <input
              type="text"
              value={dareInput}
              onChange={(e) => setDareInput(e.target.value)}
              placeholder="Enter your dare here..."
              className="flex-1 bg-gray-700 border border-gray-600 text-white rounded-l-lg p-3 focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
            <button
              onClick={handleDareSubmit}
              className="bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 text-white font-bold py-3 px-6 rounded-r-lg transition flex items-center"
            >
              <Send className="w-5 h-5 mr-2" />
              Submit
            </button>
          </div>
        </div>
        
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 border border-gray-700">
            <h3 className="text-xl font-bold mb-4 flex items-center">
              <Eye className="w-5 h-5 mr-2 text-blue-400" />
              Active Players
            </h3>
            <div className="space-y-4">
              {[1, 2, 3].map((player) => (
                <div key={player} className="bg-gray-700/50 p-4 rounded-lg border border-gray-600 flex items-center">
                  <div className="bg-gradient-to-r from-blue-500 to-purple-500 w-12 h-12 rounded-full flex items-center justify-center mr-4">
                    <User className="text-white w-6 h-6" />
                  </div>
                  <div>
                    <p className="font-bold">Player {player}</p>
                    <p className="text-gray-400 text-sm">Ready for a dare</p>
                  </div>
                </div>
              ))}
            </div>
          </div>
          
          <div className="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 border border-gray-700">
            <h3 className="text-xl font-bold mb-4">Dare Guidelines</h3>
            <ul className="space-y-3 text-gray-300">
              <li className="flex items-start">
                <div className="bg-green-500/20 p-1 rounded-full mr-3 mt-1">
                  <Zap className="w-4 h-4 text-green-400" />
                </div>
                <span>Be creative and original with your dares</span>
              </li>
              <li className="flex items-start">
                <div className="bg-yellow-500/20 p-1 rounded-full mr-3 mt-1">
                  <MessageCircle className="w-4 h-4 text-yellow-400" />
                </div>
                <span>Keep dares safe and respectful</span>
              </li>
              <li className="flex items-start">
                <div className="bg-red-500/20 p-1 rounded-full mr-3 mt-1">
                  <Heart className="w-4 h-4 text-red-400" />
                </div>
                <span>Avoid dares that could cause harm or discomfort</span>
              </li>
              <li className="flex items-start">
                <div className="bg-purple-500/20 p-1 rounded-full mr-3 mt-1">
                  <Trophy className="w-4 h-4 text-purple-400" />
                </div>
                <span>Popular dares get featured on the homepage</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  );

  // Main render
  if (currentView === 'login') return <LoginForm />;
  if (currentView === 'signup') return <SignupForm />;
  if (currentView === 'player') return <PlayerView />;
  if (currentView === 'watcher') return <WatcherView />;
  
  return <HomeView />;
};

export default App;
