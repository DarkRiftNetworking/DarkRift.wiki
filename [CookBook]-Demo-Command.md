The following is the code from the demo command, for a basic reference:

This code was last updated for V2.0.0
```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Text;

namespace DarkRift.Server.Plugins.Commands
{
    /// <summary>
    ///     Demo command for showing off basic server routing in tutorials.
    /// </summary>
    class DemoCommand : Plugin
    {
        public override Version Version => new Version(1, 0, 0);

        public override Command[] Commands
        {
            get
            {
                return new Command[]
                {
                    new Command("demo", "Redirects all traffic to all other clients for demonstration purposes.", "demo", CommandHandler)
                };
            }
        }

        public override bool ThreadSafe => true;

        volatile bool demo = false;

        public DemoCommand(PluginLoadData pluginLoadData) : base(pluginLoadData)
        {
            
        }

        void CommandHandler(object sender, CommandEventArgs e)
        {
            demo = !demo;

            if (demo)
            {
                ClientManager.ClientConnected += ClientManager_ClientConnected;

                foreach (Client client in ClientManager.GetAllClients())
                    client.MessageReceived += Client_MessageReceived;

                WriteEvent("Enabled demonstration mode.", LogType.Info);
            }
            else
            {
                ClientManager.ClientConnected -= ClientManager_ClientConnected;

                foreach (Client client in ClientManager.GetAllClients())
                    client.MessageReceived -= Client_MessageReceived;

                WriteEvent("Disabled demonstration mode.", LogType.Info);
            }
        }

        private void ClientManager_ClientConnected(object sender, ClientConnectedEventArgs e)
        {
            e.Client.MessageReceived += Client_MessageReceived;
        }

        private void Client_MessageReceived(object sender, MessageReceivedEventArgs e)
        {
            if (demo)
            {
                using (Message message = e.GetMessage())
                {
                    foreach (Client client in ClientManager.GetAllClients())
                        client.SendMessage(message, e.SendMode);
                }
            }
        }
    }
}
```