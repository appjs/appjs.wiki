import React, { useState } from 'react';
import axios from 'axios';

function App() {
  const [question, setQuestion] = useState('');
  const [response, setResponse] = useState('');
  const [loading, setLoading] = useState(false);

  const askAI = async () => {
    setLoading(true);
    try {
      const res = await axios.post(
        'https://irim-ai.p.rapidapi.com/ask',
        { question },
        {
          headers: {
            'content-type': 'application/json',
            'X-RapidAPI-Key': '6df1ba8d2amsh57f647bc3246f1bp1a4f4ajsne920ec6f53d2',
            'X-RapidAPI-Host': 'irim-ai.p.rapidapi.com',
          },
        }
      );
      setResponse(res.data.answer || JSON.stringify(res.data));
    } catch (err) {
      setResponse('Error: ' + err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex flex-col items-center justify-center bg-gray-100 px-4">
      <h1 className="text-3xl font-bold mb-4 text-center">IRIM AI Chat</h1>
      <textarea
        className="w-full max-w-lg p-3 border rounded mb-4"
        rows="4"
        placeholder="Ask IRIM AI anything..."
        value={question}
        onChange={(e) => setQuestion(e.target.value)}
      />
      <button
        onClick={askAI}
        className="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700"
        disabled={loading}
      >
        {loading ? 'Thinking...' : 'Ask'}
      </button>
      {response && (
        <div className="w-full max-w-lg mt-6 p-4 bg-white shadow rounded">
          <h2 className="font-semibold mb-2">Response:</h2>
          <p>{response}</p>
        </div>
      )}
    </div>
  );
}

export default App;
