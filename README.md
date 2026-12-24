# LINE chatbot with Flask

[Open the notebook](project1.ipynb) to explore a 2022 Google Colab prototype. A Flask webhook receives LINE events. The handlers respond to follows, text messages and button selections with templates, carousels and quick replies.

## Runtime configuration

The setup cell reads two environment variables before starting the tunnel.

| Variable | Purpose |
| --- | --- |
| `LINE_CHANNEL_ACCESS_TOKEN` | Authorize calls to the LINE Messaging API |
| `LINE_CHANNEL_SECRET` | Verify incoming webhook signatures |

Supply both through the runtime's secret store or environment. Keep their values out of notebook cells and saved output.

The original notebook uses `flask_ngrok` and the older `LineBotApi` interface. Check compatibility with your runtime before connecting a test channel.
