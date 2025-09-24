# Sustainable-Energy-and-Efficiency
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sustainable Energy & Efficiency</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(to bottom, #0c3d5a, #1c6e8c);
            color: #f5f5f5;
            line-height: 1.6;
        }
        
        header {
            background: rgba(12, 61, 90, 0.9);
            padding: 1.5rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }
        
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: #4ecdc4;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 0.5rem;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            margin-left: 2rem;
        }
        
        .nav-links a {
            color: #f5f5f5;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        .nav-links a:hover {
            color: #4ecdc4;
        }
        
        .hero {
            text-align: center;
            padding: 5rem 2rem;
            max-width: 1000px;
            margin: 0 auto;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .hero p {
            font-size: 1.4rem;
            margin-bottom: 2.5rem;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .btn {
            display: inline-block;
            background: #4ecdc4;
            color: #0c3d5a;
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: 2px solid #4ecdc4;
        }
        
        .btn:hover {
            background: transparent;
            color: #4ecdc4;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2.5rem;
            color: #4ecdc4;
        }
        
        .energy-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-bottom: 4rem;
        }
        
        .card {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 2rem;
            text-align: center;
            transition: transform 0.3s;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .card:hover {
            transform: translateY(-10px);
            background: rgba(255, 255, 255, 0.15);
        }
        
        .card i {
            font-size: 3.5rem;
            color: #4ecdc4;
            margin-bottom: 1.5rem;
        }
        
        .card h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 4rem;
        }
        
        .stat-box {
            background: rgba(78, 205, 196, 0.2);
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-box h3 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        
        .energy-chart {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 2rem;
            margin-bottom: 4rem;
            backdrop-filter: blur(10px);
        }
        
        .chart-container {
            height: 300px;
            position: relative;
            margin-top: 2rem;
        }
        
        .bar {
            position: absolute;
            bottom: 0;
            width: 50px;
            border-radius: 5px 5px 0 0;
            transition: height 0.5s;
        }
        
        .bar-label {
            position: absolute;
            bottom: -30px;
            text-align: center;
            width: 50px;
            font-size: 0.9rem;
        }
        
        .tips {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .tip {
            background: rgba(255, 255, 255, 0.1);
            padding: 1.5rem;
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }
        
        .tip h3 {
            color: #4ecdc4;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
        }
        
        .tip i {
            margin-right: 0.5rem;
        }
        
        footer {
            background: #0c3d5a;
            padding: 3rem 2rem;
            text-align: center;
            margin-top: 4rem;
        }
        
        .footer-content {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        .footer-content p {
            margin: 1.5rem 0;
        }
        
        .social-icons {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        
        .social-icons a {
            color: #f5f5f5;
            font-size: 1.5rem;
            transition: color 0.3s;
        }
        
        .social-icons a:hover {
            color: #4ecdc4;
        }
        
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">
                <i class="fas fa-leaf"></i>
                <span>EcoEnergy</span>
            </div>
            <ul class="nav-links">
                <li><a href="#sources">Energy Sources</a></li>
                <li><a href="#efficiency">Efficiency</a></li>
                <li><a href="#stats">Statistics</a></li>
                <li><a href="#tips">Tips</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>Powering the Future with Sustainable Energy</h1>
        <p>Discover how renewable energy sources and efficiency measures can reduce carbon emissions and create a sustainable future for our planet.</p>
        <a href="#sources" class="btn">Explore Solutions</a>
    </section>

    <section id="sources" class="container">
        <h2 class="section-title">Renewable Energy Sources</h2>
        <div class="energy-cards">
            <div class="card">
                <i class="fas fa-sun"></i>
                <h3>Solar Power</h3>
                <p>Harnessing energy from the sun using photovoltaic cells. Solar energy is abundant, renewable, and produces no emissions during operation.</p>
            </div>
            <div class="card">
                <i class="fas fa-wind"></i>
                <h3>Wind Energy</h3>
                <p>Using wind turbines to convert kinetic energy into electricity. Wind power is one of the fastest-growing renewable energy technologies.</p>
            </div>
            <div class="card">
                <i class="fas fa-water"></i>
                <h3>Hydroelectric</h3>
                <p>Generating power from the movement of water. Hydropower is a mature technology and provides reliable, clean electricity.</p>
            </div>
        </div>
    </section>

    <section id="stats" class="container">
        <h2 class="section-title">Energy Statistics</h2>
        <div class="stats">
            <div class="stat-box">
                <h3>29%</h3>
                <p>Global electricity from renewables</p>
            </div>
            <div class="stat-box">
                <h3>62%</h3>
                <p>Projected growth in renewables by 2030</p>
            </div>
            <div class="stat-box">
                <h3>11M</h3>
                <p>Jobs in renewable energy worldwide</p>
            </div>
            <div class="stat-box">
                <h3>26%</h3>
                <p>Reduction in carbon emissions with transition</p>
            </div>
        </div>

        <div class="energy-chart">
            <h3>Global Renewable Energy Growth</h3>
            <div class="chart-container" id="chart">
                <!-- Chart will be generated by JavaScript -->
            </div>
        </div>
    </section>

    <section id="efficiency" class="container">
        <h2 class="section-title">Energy Efficiency</h2>
        <div class="energy-cards">
            <div class="card">
                <i class="fas fa-home"></i>
                <h3>Efficient Buildings</h3>
                <p>Smart design, insulation, and energy-efficient appliances can reduce home energy consumption by 30-50%.</p>
            </div>
            <div class="card">
                <i class="fas fa-bolt"></i>
                <h3>Smart Grids</h3>
                <p>Modern electricity networks that optimize delivery and reduce energy waste through digital technology.</p>
            </div>
            <div class="card">
                <i class="fas fa-car"></i>
                <h3>Transportation</h3>
                <p>Electric vehicles and improved public transit can significantly reduce fossil fuel consumption.</p>
            </div>
        </div>
    </section>

    <section id="tips" class="container">
        <h2 class="section-title">Energy Saving Tips</h2>
        <div class="tips">
            <div class="tip">
                <h3><i class="fas fa-lightbulb"></i> Lighting</h3>
                <p>Switch to LED bulbs which use at least 75% less energy and last 25 times longer than incandescent lighting.</p>
            </div>
            <div class="tip">
                <h3><i class="fas fa-thermometer-half"></i> Thermostats</h3>
                <p>Install a programmable thermostat to reduce heating and cooling costs when you're not home.</p>
            </div>
            <div class="tip">
                <h3><i class="fas fa-plug"></i> Electronics</h3>
                <p>Use power strips to completely turn off electronics and avoid phantom energy drain when not in use.</p>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-content">
            <h3>Join the Sustainable Energy Movement</h3>
            <p>Small changes in our daily lives can collectively make a significant impact on our planet's future.</p>
            <div class="social-icons">
                <a href="https://x.com/Saurabh_S03?t=9nG6GtgBvC5_Unav1V7sxg&s=09"><i class="fab fa-twitter"></i></a>
                <a href="https://www.instagram.com/saurabh_singh065?igsh=bndzdDh5M2s1YjRw"><i class="fab fa-instagram"></i></a>
                <a href="https://www.linkedin.com/in/saurabh-singh-patel-96719b31a"><i class="fab fa-linkedin"></i></a>
            </div>
            <p>&copy; 2025 EcoEnergy. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Create energy chart
        document.addEventListener('DOMContentLoaded', function() {
            const chart = document.getElementById('chart');
            const energyData = [
                {source: 'Solar', value: 45, color: '#FFD700'},
                {source: 'Wind', value: 35, color: '#87CEEB'},
                {source: 'Hydro', value: 25, color: '#4169E1'},
                {source: 'Biomass', value: 15, color: '#8FBC8F'},
                {source: 'Geothermal', value: 10, color: '#FF6347'}
            ];
            
            const maxValue = 50;
            const spacing = 100;
            
            energyData.forEach((data, index) => {
                const barHeight = (data.value / maxValue) * 250;
                
                const bar = document.createElement('div');
                bar.className = 'bar';
                bar.style.height = `${barHeight}px`;
                bar.style.left = `${(index * spacing) + 50}px`;
                bar.style.backgroundColor = data.color;
                
                const label = document.createElement('div');
                label.className = 'bar-label';
                label.textContent = data.source;
                label.style.left = `${(index * spacing) + 50}px`;
                
                chart.appendChild(bar);
                chart.appendChild(label);
            });
            
            // Animate bars on scroll
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const bars = document.querySelectorAll('.bar');
                        bars.forEach(bar => {
                            bar.style.height = bar.style.height;
                        });
                    }
                });
            }, {threshold: 0.5});
            
            observer.observe(document.querySelector('.energy-chart'));
        });
    </script>
</body>
</html>
