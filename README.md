import 'package:flutter/material.dart';

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFF0B0E11),
      appBar: AppBar(
        backgroundColor: const Color(0xFF181A20),
        elevation: 0,
        title: const Text("UDAAN PLAY",
            style: TextStyle(fontWeight: FontWeight.bold, letterSpacing: 1.5, color: Colors.white)),
        actions: [
          _buildTopWallet(),
        ],
      ),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // 1. TOP BANNER SLIDER (Horizontal)
            _buildBanners(),

            // 2. LIVE WINNER ANNOUNCEMENT
            _buildLiveTicker(),

            // 3. MAIN POPULAR GAMES GRID
            _sectionTitle("POPULAR GAMES"),
            _buildPopularGrid(),

            // 4. FULL CASINO GAMES LIST (Dragon vs Tiger, 7 Up Down, etc.)
            _sectionTitle("ALL CASINO & CARD GAMES"),
            _buildCasinoList(),

            const SizedBox(height: 100), // Bottom space for Navigation
          ],
        ),
      ),
    );
  }

  // Wallet design for Top Bar
  Widget _buildTopWallet() {
    return Container(
      margin: const EdgeInsets.symmetric(vertical: 10, horizontal: 15),
      padding: const EdgeInsets.symmetric(horizontal: 12),
      decoration: BoxDecoration(
          color: Colors.white10,
          borderRadius: BorderRadius.circular(20),
          border: Border.all(color: Colors.white24)
      ),
      child: Row(
        children: const [
          Icon(Icons.account_balance_wallet, color: Colors.amber, size: 18),
          SizedBox(width: 8),
          Text("₹2,500", style: TextStyle(fontWeight: FontWeight.bold, color: Colors.white)),
        ],
      ),
    );
  }

  // Horizontal Scrolling Banners
  Widget _buildBanners() {
    return SizedBox(
      height: 160,
      child: ListView(
        scrollDirection: Axis.horizontal,
        padding: const EdgeInsets.all(15),
        children: [
          _promoBanner("AVIATOR", "Win up to 100x cash", Colors.redAccent),
          _promoBanner("JACKPOT", "Win ₹50,000 Today", Colors.blueAccent),
          _promoBanner("WINGO", "Color Prediction", Colors.purpleAccent),
        ],
      ),
    );
  }

  Widget _promoBanner(String title, String sub, Color color) {
    return Container(
      width: 280,
      margin: const EdgeInsets.only(right: 15),
      decoration: BoxDecoration(
        borderRadius: BorderRadius.circular(20),
        gradient: LinearGradient(
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
            colors: [color.withOpacity(0.7), color]
        ),
      ),
      child: Padding(
        padding: const EdgeInsets.all(20),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(title, style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold, color: Colors.white)),
            Text(sub, style: const TextStyle(color: Colors.white70)),
          ],
        ),
      ),
    );
  }

  // Live Winner Feed
  Widget _buildLiveTicker() {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.symmetric(vertical: 10, horizontal: 15),
      margin: const EdgeInsets.symmetric(horizontal: 15),
      decoration: BoxDecoration(
          color: Colors.pinkAccent.withOpacity(0.1),
          borderRadius: BorderRadius.circular(10)
      ),
      child: Row(
        children: const [
          Icon(Icons.campaign, color: Colors.pinkAccent, size: 20),
          SizedBox(width: 10),
          Expanded(
            child: Text("User 982*** just won ₹5,000 in Aviator!",
                style: TextStyle(fontSize: 12, color: Colors.white70), overflow: TextOverflow.ellipsis),
          ),
        ],
      ),
    );
  }

  // 4 Main Games Grid
  Widget _buildPopularGrid() {
    return GridView.count(
      shrinkWrap: true,
      physics: const NeverScrollableScrollPhysics(),
      crossAxisCount: 2,
      padding: const EdgeInsets.symmetric(horizontal: 15),
      mainAxisSpacing: 15,
      crossAxisSpacing: 15,
      childAspectRatio: 1.3,
      children: [
        _gameCard("Aviator", Icons.flight_takeoff, Colors.red, "₹10"),
        _gameCard("Wingo", Icons.color_lens, Colors.green, "₹1"),
        _gameCard("Ludo", Icons.grid_view_rounded, Colors.blue, "₹5"),
        _gameCard("Mines", Icons.dangerous, Colors.orange, "₹10"),
      ],
    );
  }

  Widget _gameCard(String name, IconData icon, Color color, String price) {
    return Container(
      decoration: BoxDecoration(
          color: const Color(0xFF181A20),
          borderRadius: BorderRadius.circular(20),
          border: Border.all(color: Colors.white.withOpacity(0.05))
      ),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(icon, color: color, size: 30),
          const SizedBox(height: 8),
          Text(name, style: const TextStyle(fontWeight: FontWeight.bold, color: Colors.white)),
          Text("Min: $price", style: const TextStyle(color: Colors.white38, fontSize: 10)),
        ],
      ),
    );
  }

  // The Big Casino List (As per your printout)
  Widget _buildCasinoList() {
    final List<Map<String, dynamic>> casinoGames = [
      {"name": "Dragon vs Tiger", "icon": Icons.pets, "color": Colors.orange, "price": "₹20"},
      {"name": "7 Up Down", "icon": Icons.swap_vert_circle_outlined, "color": Colors.blue, "price": "₹10"},
      {"name": "Teen Patti", "icon": Icons.style, "color": Colors.red, "price": "₹5"},
      {"name": "Andar Bahar", "icon": Icons.compare_arrows_rounded, "color": Colors.teal, "price": "₹10"},
      {"name": "Baccarat", "icon": Icons.sd_card_alert_outlined, "color": Colors.purple, "price": "₹50"},
    ];

    return ListView.builder(
      shrinkWrap: true,
      physics: const NeverScrollableScrollPhysics(),
      itemCount: casinoGames.length,
      padding: const EdgeInsets.all(15),
      itemBuilder: (context, index) {
        return Container(
          margin: const EdgeInsets.only(bottom: 12),
          padding: const EdgeInsets.all(12),
          decoration: BoxDecoration(
              color: const Color(0xFF181A20),
              borderRadius: BorderRadius.circular(15),
              border: Border.all(color: Colors.white10)
          ),
          child: Row(
            children: [
              Icon(casinoGames[index]['icon'], color: casinoGames[index]['color'], size: 28),
              const SizedBox(width: 15),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(casinoGames[index]['name'],
                        style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16, color: Colors.white)),
                    Text("Entry: ${casinoGames[index]['price']}",
                        style: const TextStyle(color: Colors.white38, fontSize: 12)),
                  ],
                ),
              ),
              ElevatedButton(
                onPressed: () {},
                style: ElevatedButton.styleFrom(
                    backgroundColor: Colors.pinkAccent,
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10))
                ),
                child: const Text("PLAY", style: TextStyle(fontSize: 12, color: Colors.white)),
              )
            ],
          ),
        );
      },
    );
  }

  Widget _sectionTitle(String title) {
    return Padding(
      padding: const EdgeInsets.only(left: 20, top: 25, bottom: 10),
      child: Text(title,
          style: const TextStyle(fontSize: 12, fontWeight: FontWeight.bold, color: Colors.white38, letterSpacing: 1)),
    );
  }
}
