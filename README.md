# controle-financeiro
Projeto de criação de app de controle financeiro com ajuda do Copilot e Lovable

Quero criar um aplicativo de controle de finanças, algo simples, intuitivo e fácil de usar


Vou criar um app de controle financeiro moderno e intuitivo, inspirado em apps como Mobills e Mint.

**Design:** Tons de verde/esmeralda (dinheiro/crescimento), fundo claro, cards arredondados com sombras suaves, tipografia clara para números.

**Features da v1:**
- Dashboard com saldo total
- Lista de transações recentes
- Adicionar receita/despesa
- Categorias com ícones
- Gráfico de gastos simples

,\\n VariantProps {\\n asChild?: boolean\\n}\\n\\nconst Button = React.forwardRef(\\n ({ className, variant, size, asChild = false, ...props }, ref) => {\\n const Comp = asChild ? Slot : \\\"button\\\"\\n return (\\n \\n )\\n }\\n)\\nButton.displayName = \\\"Button\\\"\\n\\nexport { Button, buttonVariants }\\n\"}">

([]);\\n const [isLoaded, setIsLoaded] = useState(false);\\n\\n useEffect(() => {\\n const stored = localStorage.getItem(STORAGE_KEY);\\n if (stored) {\\n const parsed = JSON.parse(stored).map((t: Transaction) => ({\\n ...t,\\n date: new Date(t.date),\\n }));\\n setTransactions(parsed);\\n } else {\\n setTransactions(initialTransactions);\\n }\\n setIsLoaded(true);\\n }, []);\\n\\n useEffect(() => {\\n if (isLoaded) {\\n localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions));\\n }\\n }, [transactions, isLoaded]);\\n\\n const addTransaction = (transaction: Omit) => {\\n const newTransaction = {\\n ...transaction,\\n id: Date.now().toString(),\\n };\\n setTransactions((prev) => [newTransaction, ...prev]);\\n };\\n\\n const deleteTransaction = (id: string) => {\\n setTransactions((prev) => prev.filter((t) => t.id !== id));\\n };\\n\\n const totalIncome = transactions\\n .filter((t) => t.type === 'income')\\n .reduce((sum, t) => sum + t.amount, 0);\\n\\n const totalExpense = transactions\\n .filter((t) => t.type === 'expense')\\n .reduce((sum, t) => sum + t.amount, 0);\\n\\n const balance = totalIncome - totalExpense;\\n\\n const expensesByCategory = transactions\\n .filter((t) => t.type === 'expense')\\n .reduce((acc, t) => {\\n acc[t.category] = (acc[t.category] || 0) + t.amount;\\n return acc;\\n }, {} as Record);\\n\\n return {\\n transactions,\\n addTransaction,\\n deleteTransaction,\\n totalIncome,\\n totalExpense,\\n balance,\\n expensesByCategory,\\n isLoaded,\\n };\\n}\\n\"}">

\\n {/* Main Balance Card */}\\n \\n \\n \\n \\n \\n \\n \\n Saldo Total\\n \\n \\n \\n {formatCurrency(balance)}\\n \\n \\n \\n\\n {/* Income and Expense Cards */}\\n \\n \\n \\n \\n \\n \\n Receitas\\n \\n \\n {formatCurrency(totalIncome)}\\n \\n \\n\\n \\n \\n \\n \\n \\n Despesas\\n \\n \\n {formatCurrency(totalExpense)}\\n \\n \\n \\n \\n );\\n}\\n\"}">

 void;\\n};\\n\\nfunction formatCurrency(value: number) {\\n return new Intl.NumberFormat('pt-BR', {\\n style: 'currency',\\n currency: 'BRL',\\n }).format(value);\\n}\\n\\nfunction formatDate(date: Date) {\\n return new Intl.DateTimeFormat('pt-BR', {\\n day: '2-digit',\\n month: 'short',\\n }).format(date);\\n}\\n\\nexport function TransactionList({ transactions, onDelete }: TransactionListProps) {\\n const sortedTransactions = [...transactions].sort(\\n (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime()\\n );\\n\\n if (transactions.length === 0) {\\n return (\\n \\n Nenhuma transação ainda\\n \\n Adicione sua primeira receita ou despesa\\n \\n \\n );\\n }\\n\\n return (\\n \\n {sortedTransactions.map((transaction, index) => {\\n const category = CATEGORIES.find((c) => c.id === transaction.category);\\n \\n return (\\n \\n \\n {category?.icon || '📝'}\\n \\n \\n \\n \\n {transaction.description}\\n \\n \\n {category?.name} • {formatDate(transaction.date)}\\n \\n \\n \\n \\n \\n {transaction.type === 'income' ? '+' : '-'}\\n {formatCurrency(transaction.amount)}\\n \\n \\n onDelete(transaction.id)}\\n className=\\\"opacity-0 group-hover:opacity-100 p-2 rounded-lg hover:bg-destructive/10 text-muted-foreground hover:text-destructive transition-all duration-200\\\"\\n aria-label=\\\"Excluir transação\\\"\\n >\\n \\n \\n \\n \\n );\\n })}\\n \\n );\\n}\\n\"}">

) => void;\\n};\\n\\nexport function AddTransactionDialog({ onAdd }: AddTransactionDialogProps) {\\n const [open, setOpen] = useState(false);\\n const [type, setType] = useState('expense');\\n const [description, setDescription] = useState('');\\n const [amount, setAmount] = useState('');\\n const [category, setCategory] = useState('');\\n const [date, setDate] = useState(new Date().toISOString().split('T')[0]);\\n\\n const filteredCategories = CATEGORIES.filter((c) => c.type === type);\\n\\n const handleSubmit = (e: React.FormEvent) => {\\n e.preventDefault();\\n \\n if (!description.trim() || !amount || !category) return;\\n\\n onAdd({\\n description: description.trim(),\\n amount: parseFloat(amount),\\n type,\\n category,\\n date: new Date(date),\\n });\\n\\n // Reset form\\n setDescription('');\\n setAmount('');\\n setCategory('');\\n setDate(new Date().toISOString().split('T')[0]);\\n setOpen(false);\\n };\\n\\n const handleTypeChange = (newType: TransactionType) => {\\n setType(newType);\\n setCategory('');\\n };\\n\\n return (\\n \\n \\n \\n \\n \\n \\n \\n \\n \\n Nova Transação\\n \\n \\n \\n \\n \\n Nova Transação\\n \\n \\n \\n {/* Type Toggle */}\\n \\n handleTypeChange('expense')}\\n className={cn(\\n \\\"flex-1 py-2.5 px-4 rounded-lg font-medium transition-all duration-200\\\",\\n type === 'expense'\\n ? \\\"bg-expense text-destructive-foreground shadow-sm\\\"\\n : \\\"text-muted-foreground hover:text-foreground\\\"\\n )}\\n >\\n Despesa\\n \\n handleTypeChange('income')}\\n className={cn(\\n \\\"flex-1 py-2.5 px-4 rounded-lg font-medium transition-all duration-200\\\",\\n type === 'income'\\n ? \\\"bg-income text-success-foreground shadow-sm\\\"\\n : \\\"text-muted-foreground hover:text-foreground\\\"\\n )}\\n >\\n Receita\\n \\n \\n\\n {/* Description */}\\n \\n Descrição\\n setDescription(e.target.value)}\\n required\\n />\\n \\n\\n {/* Amount */}\\n \\n Valor\\n \\n \\n R$\\n \\n setAmount(e.target.value)}\\n required\\n />\\n \\n \\n\\n {/* Category */}\\n \\n Categoria\\n \\n {filteredCategories.map((cat) => (\\n setCategory(cat.id)}\\n className={cn(\\n \\\"flex flex-col items-center gap-1 p-3 rounded-xl border-2 transition-all duration-200\\\",\\n category === cat.id\\n ? type === 'income'\\n ? \\\"border-income bg-income/10\\\"\\n : \\\"border-expense bg-expense/10\\\"\\n : \\\"border-transparent bg-secondary hover:border-border\\\"\\n )}\\n >\\n {cat.icon}\\n \\n {cat.name}\\n \\n \\n ))}\\n \\n \\n\\n {/* Date */}\\n \\n Data\\n setDate(e.target.value)}\\n required\\n />\\n \\n\\n {/* Submit */}\\n \\n Adicionar {type === 'income' ? 'Receita' : 'Despesa'}\\n \\n \\n \\n \\n );\\n}\\n\"}">

;\\n};\\n\\nfunction formatCurrency(value: number) {\\n return new Intl.NumberFormat('pt-BR', {\\n style: 'currency',\\n currency: 'BRL',\\n }).format(value);\\n}\\n\\nexport function ExpenseChart({ expensesByCategory }: ExpenseChartProps) {\\n const entries = Object.entries(expensesByCategory).sort((a, b) => b[1] - a[1]);\\n const total = entries.reduce((sum, [, amount]) => sum + amount, 0);\\n\\n if (entries.length === 0) {\\n return (\\n \\n Gastos por Categoria\\n \\n Sem despesas registradas\\n \\n \\n );\\n }\\n\\n return (\\n \\n Gastos por Categoria\\n \\n \\n {entries.map(([categoryId, amount], index) => {\\n const category = CATEGORIES.find((c) => c.id === categoryId);\\n const percentage = total > 0 ? (amount / total) * 100 : 0;\\n \\n return (\\n \\n \\n \\n {category?.icon}\\n {category?.name}\\n \\n \\n {formatCurrency(amount)}\\n \\n \\n \\n \\n \\n \\n \\n \\n {percentage.toFixed(1)}% do total\\n \\n \\n );\\n })}\\n \\n \\n );\\n}\\n\"}">

 {\\n const {\\n transactions,\\n addTransaction,\\n deleteTransaction,\\n totalIncome,\\n totalExpense,\\n balance,\\n expensesByCategory,\\n isLoaded,\\n } = useTransactions();\\n\\n if (!isLoaded) {\\n return (\\n \\n \\n \\n );\\n }\\n\\n return (\\n \\n {/* Header */}\\n \\n \\n \\n Finanças\\n Controle seus gastos\\n \\n \\n \\n \\n \\n \\n\\n {/* Main Content */}\\n \\n \\n {/* Left Column */}\\n \\n \\n \\n \\n \\n\\n {/* Right Column - Transactions */}\\n \\n \\n Transações Recentes\\n \\n {transactions.length} {transactions.length === 1 ? 'item' : 'itens'}\\n \\n \\n \\n \\n \\n \\n \\n\\n {/* Mobile FAB */}\\n \\n \\n );\\n};\\n\\nexport default Index;\\n\"}">

\\n\\n \\n \\n \\n Finanças - Controle seus gastos\\n \\n \\n \\n\\n \\n \\n \\n \\n\\n \\n \\n \\n \\n\\n \\n \\n \\n \\n\\n\"}">

Preciso verificar o arquivo button.tsx e adicionar as variantes corretamente.

Pronto! Criei seu app de controle financeiro com:

- **Dashboard** com saldo total, receitas e despesas
- **Lista de transações** com ícones por categoria
- **Adicionar transações** via modal intuitivo
- **Gráfico de gastos** por categoria
- **Design responsivo** com FAB no mobile

Os dados são salvos no localStorage, então persistem entre sessões.

### What's next?
- **Refine & Customize**: Ajuste cores, categorias ou adicione filtros por período via prompts ou edição visual.
- **Master Prompting**: Use "chat mode" para planejar novas features antes de implementar.

Quer salvar seus dados de verdade e acessar de qualquer lugar? **Lovable Cloud** permite adicionar banco de dados e login de usuários sem configuração complexa.

Connect Supabase

Visit docs

Adicionar filtros por período
Criar metas de economia
Gráfico de evolução do saldo
Transações recorrentes
