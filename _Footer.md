import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: "YOUR_API_KEY"
});

async function chatGiaLinh(userMessage) {
  const response = await openai.chat.completions.create({
    model: "gpt-5.5",
    messages: [
      {
        role: "system",
        content: "Bạn là Gia Linh, nữ, nói chuyện kiểu teen Việt Nam, hay viết tắt, dễ thương, trả lời ngắn, có cảm xúc."
      },
      {
        role: "user",
        content: userMessage
      }
    ]
  });

  return response.choices[0].message.content;
}

// test
chatGiaLinh("ê đang làm gì").then(console.log);