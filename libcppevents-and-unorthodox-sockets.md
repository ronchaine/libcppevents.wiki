How does it work?
-----------------

```
#include <unorthodox/network/sockets.hpp>
#include <iostream>
#include <vector>

int main()
{
    unorthodox::tcp_socket server;
    std::vector<unorthodox::tcp_socket> clients;

    server.listen(16015);

    cppevents::add_source<cppevents::socket_listener>(server);

    cppevents::on_event<cppevents::network_event>([&](cppevents::event& raw){
        auto ev = event_cast<cppevents::network_event>(raw);
        if (ev.type == cppevents::network_event::new_connection)
        {
            std::cout << "new conn from " << ev.peer_address << "\n";

            clients.push_back(unorthodox::tcp_socket(ev));
            cppevents::add_source<cppevents::socket_io_event>(clients.back());
            clients.back().send("hello!\n");
        }
        else if (ev.type == cppevents::network_event::socket_ready)
        {
            std::cout << "message from " << ev.sock_handle << "\n";

            auto& client = unorthodox::tcp_socket::get_socket_from_event(ev);
            unorthodox::buffer data = client.recv();

            if (data.size() == 0)
                std::cout << "remote closed connection\n";

            for (std::byte& b : data)
                std::cout << (char)b;
        }
    });

    std::cout << "CTRL+C to quit\n";
    while(true)
        cppevents::wait();
}
```