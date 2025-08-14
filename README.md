const express = require('express');
const axios = require('axios');
const app = express();

app.use(express.json());

const TELEGRAM_BOT_TOKEN = '8368265957:AAFGd6E2YoUjP01W7Edu-c5uESX_RbwATpY';

// POST /api/start-game
app.post('/api/start-game', async (req, res) => {
  const { chatId } = req.body;
  if (!chatId) {
    return res.status(400).json({ message: 'chatId is required in request body' });
  }

  try {
    // Send a message to the Telegram user to start the game
    await axios.post(`https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage`, {
      chat_id: chatId,
      text: 'ðŸŽ® Game started! Good luck and have fun!'
    });

    res.json({ message: 'Game started and user notified via Telegram!' });
  } catch (error) {
    console.error('Error sending message to Telegram:', error.message);
    res.status(500).json({ message: 'Failed to contact Telegram API' });
  }
});

// GET /api/user/balance
app.get('/api/user/balance', (req, res) => {
  // In real use, fetch balance from database via chatId or auth
  const mockBalance = 150.75; // Example balance value

  res.json({ balance: mockBalance });
});

// GET /api/user/rewards
app.get('/api/user/rewards', (req, res) => {
  // In real use, fetch rewards from database via chatId or auth
  const mockRewards = ['10% Off Coupon', 'Free Spin', 'Bonus Coins'];

  res.json({ rewards: mockRewards });
});

// Start the server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Backend server running on port ${PORT}`);
});
