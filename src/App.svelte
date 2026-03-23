<script>
  let selectedLibrary = 'ethers'
  let providerName = 'Pali Wallet'
  let address = ''
  let balance = ''
  let status = 'Esperando conexion...'
  let isConnecting = false

  function getInjectedProvider() {
    if (typeof window === 'undefined') return null

    if (window.pali?.ethereum) {
      providerName = 'Pali Wallet'
      return window.pali.ethereum
    }

    if (window.ethereum) {
      providerName = 'Proveedor EVM detectado'
      return window.ethereum
    }

    return null
  }

  function shortAddress(value) {
    if (!value) return ''
    return `${value.slice(0, 6)}...${value.slice(-4)}`
  }

  async function connectWithEthers(provider) {
    const { BrowserProvider, formatEther } = await import('ethers')
    const ethersProvider = new BrowserProvider(provider)
    await provider.request({ method: 'eth_requestAccounts' })

    const signer = await ethersProvider.getSigner()
    const userAddress = await signer.getAddress()
    const userBalanceWei = await ethersProvider.getBalance(userAddress)

    address = userAddress
    balance = `${Number(formatEther(userBalanceWei)).toFixed(6)} ETH`
  }

  async function connectWithWeb3(provider) {
    const { default: Web3 } = await import('web3')
    const web3 = new Web3(provider)
    await provider.request({ method: 'eth_requestAccounts' })

    const accounts = await web3.eth.getAccounts()
    const userAddress = accounts[0] || ''
    const userBalanceWei = await web3.eth.getBalance(userAddress)

    address = userAddress
    balance = `${Number(web3.utils.fromWei(userBalanceWei, 'ether')).toFixed(6)} ETH`
  }

  async function connectWallet() {
    const provider = getInjectedProvider()

    if (!provider) {
      status = 'No se encontro Pali Wallet. Instala la extension para continuar.'
      address = ''
      balance = ''
      return
    }

    isConnecting = true
    status = `Conectando con ${providerName} usando ${selectedLibrary}...`

    try {
      if (selectedLibrary === 'ethers') {
        await connectWithEthers(provider)
      } else {
        await connectWithWeb3(provider)
      }

      status = 'Conexion exitosa'
    } catch (error) {
      console.error(error)
      status = 'No fue posible conectar la wallet o leer los datos.'
      address = ''
      balance = ''
    } finally {
      isConnecting = false
    }
  }
</script>

<main class="page">
  <section class="card">
    <p class="badge">Pali Wallet Dashboard</p>
    <h1>Conecta tu wallet y consulta tu cuenta</h1>
    <p class="subtitle">Revisa tu direccion y saldo en tiempo real con la libreria que prefieras.</p>

    <label class="label" for="library">Libreria</label>
    <select id="library" bind:value={selectedLibrary} class="select">
      <option value="ethers">Ethers.js</option>
      <option value="web3">Web3.js</option>
    </select>

    <button class="button" on:click={connectWallet} disabled={isConnecting}>
      {isConnecting ? 'Conectando...' : `Iniciar sesion con ${providerName}`}
    </button>

    <div class="grid">
      <article>
        <h2>Estado</h2>
        <p>{status}</p>
      </article>
      <article>
        <h2>Direccion</h2>
        <p class="mono">{address || '-'}</p>
        {#if address}
          <small>{shortAddress(address)}</small>
        {/if}
      </article>
      <article>
        <h2>Saldo</h2>
        <p class="mono">{balance || '-'}</p>
      </article>
    </div>
  </section>
</main>
