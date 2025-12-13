# Analisador de Investimentos com ML

🤖 **Analisador de Portfolio de Investimentos com Machine Learning** - Modelos preditivos para análise de séries temporais e previsão de preços de ativos financeiros.

## 📊 Funcionalidades

- **Modelos de Predição**: LSTM, ARIMA, Prophet para previsão de preços
- **Análise de Risco**: Cálculo de volatilidade, VaR e métricas de risco
- **Portfolio Optimization**: Otimização de alocação de ativos
- **Análise Técnica**: Indicadores TA e análise de tendências
- **Backtesting**: Teste de estratégias em dados históricos
- **Visualizações**: Gráficos interativos com Plotly
- **API REST**: Endpoints para integração

## 🛠️ Tecnologias

- **Python 3.8+**
- **TensorFlow/Keras**: Modelos de Deep Learning
- **Scikit-learn**: Machine Learning clássico
- **Pandas & NumPy**: Análise de dados
- **FastAPI**: API REST
- **Plotly**: Visualizações interativas

## 📈 Instalação

```bash
git clone https://github.com/danilodk/ml-investment-analyzer.git
cd ml-investment-analyzer
pip install -r requirements.txt
```

## 🚀 Uso Rápido

```python
from analyzer import PortfolioAnalyzer

# Inicializar analisador
analyzer = PortfolioAnalyzer(
    tickers=['PETR4.SA', 'VALE3.SA', 'ITUB4.SA'],
    period='1y'
)

# Prever preços
forecasts = analyzer.forecast(days=30)

# Analisar risco
risk_metrics = analyzer.calculate_risk()

# Otimizar portfolio
optimal_weights = analyzer.optimize_portfolio()

print(f"Previsão: {forecasts}")
print(f"Risco: {risk_metrics}")
print(f"Pesos ótimos: {optimal_weights}")
```

## 📚 Estrutura do Projeto

```
ml-investment-analyzer/
├── analyzer/
│   ├── models.py           # Modelos de ML
│   ├── risk_manager.py     # Análise de risco
│   ├── portfolio.py        # Otimização de portfolio
│   └── visualizer.py       # Visualizações
├── data/
│   └── historical/         # Dados históricos
├── api/
│   └── app.py              # API FastAPI
├── notebooks/
│   └── analysis.ipynb      # Análises exploratórias
├── requirements.txt        # Dependências
└── README.md              # Este arquivo
```

## 🔍 Exemplos de Modelos

### LSTM (Long Short-Term Memory)
- Redes neurais recorrentes para previsão de séries temporais
- Captura dependências de longo prazo
- Ideal para previsão de preços de ações

### ARIMA
- AutoRegressive Integrated Moving Average
- Estatístico clássico para séries temporais
- Bom para tendências de curto prazo

### Prophet
- Algoritmo do Facebook para forecasting
- Lida bem com sazonalidade
- Robusto com dados ausentes

## 📊 Métricas de Desempenho

- **MAE**: Mean Absolute Error
- **RMSE**: Root Mean Squared Error
- **Sharpe Ratio**: Retorno ajustado ao risco
- **Max Drawdown**: Máxima redução de valor
- **Correlation Matrix**: Correlação entre ativos

## 🧪 Testes

```bash
pytest tests/
pytest tests/ --cov=analyzer  # Com cobertura
```

## 📖 Documentação

Documentação completa disponível em [docs/](./docs/)

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/minha-feature`)
3. Commit suas mudanças (`git commit -m 'Adicionar minha feature'`)
4. Push para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

## 📄 Licença

MIT License - veja o arquivo LICENSE para detalhes

## 📧 Contato

- Autor: Danilo Araujo
- Email: seu.email@exemplo.com
- GitHub: [@danilodk](https://github.com/danilodk)
