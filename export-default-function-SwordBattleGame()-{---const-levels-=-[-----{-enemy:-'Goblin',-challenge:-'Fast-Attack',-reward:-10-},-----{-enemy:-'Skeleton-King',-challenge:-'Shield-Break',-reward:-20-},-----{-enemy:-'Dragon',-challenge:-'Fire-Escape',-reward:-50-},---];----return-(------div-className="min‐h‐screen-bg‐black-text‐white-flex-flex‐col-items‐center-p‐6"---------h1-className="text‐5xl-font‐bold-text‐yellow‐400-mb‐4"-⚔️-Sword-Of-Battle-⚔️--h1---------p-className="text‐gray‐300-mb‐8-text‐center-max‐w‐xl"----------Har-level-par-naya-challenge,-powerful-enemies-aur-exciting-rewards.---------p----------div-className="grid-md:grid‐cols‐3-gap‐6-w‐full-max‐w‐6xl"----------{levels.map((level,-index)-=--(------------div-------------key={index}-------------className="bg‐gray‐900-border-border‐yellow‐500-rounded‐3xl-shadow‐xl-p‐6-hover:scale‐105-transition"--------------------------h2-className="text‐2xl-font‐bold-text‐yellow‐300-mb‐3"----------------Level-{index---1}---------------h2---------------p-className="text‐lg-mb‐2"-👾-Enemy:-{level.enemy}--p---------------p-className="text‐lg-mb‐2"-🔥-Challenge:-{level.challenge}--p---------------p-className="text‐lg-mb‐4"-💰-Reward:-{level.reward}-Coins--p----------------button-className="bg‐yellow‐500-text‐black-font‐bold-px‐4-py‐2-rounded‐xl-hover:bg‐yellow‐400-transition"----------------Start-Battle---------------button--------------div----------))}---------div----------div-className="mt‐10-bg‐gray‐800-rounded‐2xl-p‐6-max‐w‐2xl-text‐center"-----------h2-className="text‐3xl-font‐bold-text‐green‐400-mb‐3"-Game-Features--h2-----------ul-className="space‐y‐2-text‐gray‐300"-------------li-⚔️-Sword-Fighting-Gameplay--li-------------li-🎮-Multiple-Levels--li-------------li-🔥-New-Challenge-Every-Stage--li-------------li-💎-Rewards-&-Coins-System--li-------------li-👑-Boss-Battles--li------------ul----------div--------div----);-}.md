export default function SwordBattleGame() {
  const levels = [
    { enemy: 'Goblin', challenge: 'Fast Attack', reward: 10 },
    { enemy: 'Skeleton King', challenge: 'Shield Break', reward: 20 },
    { enemy: 'Dragon', challenge: 'Fire Escape', reward: 50 },
  ];

  return (
    <div className="min-h-screen bg-black text-white flex flex-col items-center p-6">
      <h1 className="text-5xl font-bold text-yellow-400 mb-4">⚔️ Sword Of Battle ⚔️</h1>
      <p className="text-gray-300 mb-8 text-center max-w-xl">
        Har level par naya challenge, powerful enemies aur exciting rewards.
      </p>

      <div className="grid md:grid-cols-3 gap-6 w-full max-w-6xl">
        {levels.map((level, index) => (
          <div
            key={index}
            className="bg-gray-900 border border-yellow-500 rounded-3xl shadow-xl p-6 hover:scale-105 transition"
          >
            <h2 className="text-2xl font-bold text-yellow-300 mb-3">
              Level {index + 1}
            </h2>
            <p className="text-lg mb-2">👾 Enemy: {level.enemy}</p>
            <p className="text-lg mb-2">🔥 Challenge: {level.challenge}</p>
            <p className="text-lg mb-4">💰 Reward: {level.reward} Coins</p>

            <button className="bg-yellow-500 text-black font-bold px-4 py-2 rounded-xl hover:bg-yellow-400 transition">
              Start Battle
            </button>
          </div>
        ))}
      </div>

      <div className="mt-10 bg-gray-800 rounded-2xl p-6 max-w-2xl text-center">
        <h2 className="text-3xl font-bold text-green-400 mb-3">Game Features</h2>
        <ul className="space-y-2 text-gray-300">
          <li>⚔️ Sword Fighting Gameplay</li>
          <li>🎮 Multiple Levels</li>
          <li>🔥 New Challenge Every Stage</li>
          <li>💎 Rewards & Coins System</li>
          <li>👑 Boss Battles</li>
        </ul>
      </div>
    </div>
  );
}
