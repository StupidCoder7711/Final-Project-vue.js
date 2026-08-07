<script setup>
import { ref } from 'vue'
import shoes1 from './assets/shoes/pngegg.png'
import shoes2 from './assets/shoes/shoes-2.jfif'
import shoes3 from './assets/shoes/shoes-3.jfif'
import shoes4 from './assets/shoes/shoes-4.jfif'
import shoes5 from './assets/shoes/shoes-5.jfif'
import shoes6 from './assets/shoes/shoes-6.jfif'
import shoes7 from './assets/shoes/shoes-7.jfif'
import shoes8 from './assets/shoes/shoes-8.jfif'
import shoes9 from './assets/shoes/shoes-9.jfif'

const shoes = ref([
  {
    name: 'Pull Down Machine',
    priceThrough: 'Rp. 21.000.000,-',
    price: '19.000.000',
    img: shoes1,
    id: 1,
  },
  {
    name: 'Grey Jordan',
    priceThrough: 'Rp. 12.000.000,-',
    price: '10000000',
    img: shoes2,
    id: 2,
  },
  {
    name: 'White Jordan',
    priceThrough: 'Rp. 9.000.000,-',
    price: '5000000',
    img: shoes3,
    id: 3,
  },
  {
    name: 'Black-white Jordan',
    priceThrough: 'Rp. 10.000.000,-',
    price: '7000000',
    img: shoes4,
    id: 4,
  },
  {
    name: 'Blue Jordan',
    priceThrough: 'Rp. 18.000.000,-',
    price: '16000000',
    img: shoes5,
    id: 5,
  },
  {
    name: 'White-black Jordan',
    priceThrough: 'Rp. 20.000.000,-',
    price: '19000000',
    img: shoes6,
    id: 6,
  },
  {
    name: 'Blue-black Jordan',
    priceThrough: 'Rp. 5.000.000,-',
    price: '3500000',
    img: shoes7,
    id: 7,
  },
  {
    name: 'Green Jordan',
    priceThrough: 'Rp. 8.000.000,-',
    price: '3500000',
    img: shoes8,
    id: 8,
  },
  {
    name: 'Yellow Jordan',
    priceThrough: 'Rp. 7.000.000,-',
    price: '3500000',
    img: shoes9,
    id: 9,
  },
])

const details = ref({ ...shoes.value[0] })
const sizeList = [35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 100]
const qty = ref(1)
const packing = ref('Normal')
const size = ref(35)
const cart = ref([])
const req = ref('')
const total = ref(0)
const totalQty = ref(0)
const showOverlay = ref(false)
const showCart = ref(false)

function changeDetails(id) {
  const shoe = shoes.value.find((item) => item.id === id)
  if (shoe) {
    details.value = { ...shoe }
    showOverlay.value = true
  }
}

function incQty() {
  qty.value += 1
}

function decQty() {
  qty.value -= 1
  if (qty.value < 0) {
    qty.value = 0
  }
}

function changeSize(event) {
  size.value = event.target.value
}

function changePacking(input) {
  packing.value = input
}

function addReq(event) {
  req.value = event.target.value
}

function resetValue() {
  qty.value = 1
  packing.value = 'Normal'
  size.value = 35
  req.value = ''
}

function closeOverlay() {
  showOverlay.value = false
  resetValue()
}

function closeCart() {
  showCart.value = false
}

function addCart() {
  cart.value.push({
    qty: qty.value,
    packing: packing.value,
    size: size.value,
    name: details.value.name,
    price: details.value.price,
    req: req.value,
    img: details.value.img,
    id: Date.now(),
  })
  total.value += Number(details.value.price) * Number(qty.value)
  totalQty.value += Number(qty.value)
  closeOverlay()
}

function removeCartItem(id) {
  const item = cart.value.find((cartItem) => cartItem.id === id)
  if (item) {
    total.value -= Number(item.price) * Number(item.qty)
    totalQty.value -= Number(item.qty)
  }
  cart.value = cart.value.filter((cartItem) => cartItem.id !== id)
}

function buyDetail() {
  alert(
    `Success buy ${qty.value} ${details.value.name}, total: Rp. ${details.value.price},-`,
  )
  closeOverlay()
}

function buyCart() {
  alert(`Success buy ${totalQty.value} shoes, total: Rp. ${total.value},-`)
  cart.value = []
  total.value = 0
  totalQty.value = 0
  closeCart()
}
</script>

<template>
  <div id="wrapper">
    <section
      class="cartOverlay"
      :class="{ display: showCart }"
      @click.self="closeCart"
    >
      <div class="cartList">
        <h2 v-if="cart.length === 0">Cart is Empty</h2>
        <div v-else class="cart">
          <h2>Cart <span>List</span></h2>
          <div
            v-for="keranjang in cart"
            :key="keranjang.id"
            class="item"
          >
            <img :src="keranjang.img" :alt="keranjang.name" />
            <div class="itemInfo">
              <h2>{{ keranjang.name }}</h2>
              <p>Size: {{ keranjang.size }}</p>
              <p>Jumlah: {{ keranjang.qty }}</p>
              <p>Packaging: {{ keranjang.packing }}</p>
              <p v-if="keranjang.req.length > 0">Note: {{ keranjang.req }}</p>
              <p>Rp. {{ keranjang.price }},-</p>
            </div>
            <input
              type="button"
              value="hapus"
              @click="removeCartItem(keranjang.id)"
            />
          </div>
          <h2>Total: Rp. {{ total }},-</h2>
          <input type="button" value="Buy" @click="buyCart" />
        </div>
      </div>
    </section>

    <section
      class="overlay"
      :class="{ display: showOverlay }"
      @click.self="closeOverlay"
    >
      <div class="modal">
        <img :src="details.img" :alt="details.name" />
        <div class="order">
          <h2>{{ details.name }}</h2>
          <h3>{{ details.priceThrough }}</h3>
          <h3>Rp. {{ details.price }},-</h3>
          <div class="inputContainer">
            <label for="size">Max Weight (Kg)</label>
            <select id="size" :value="size" @change="changeSize">
              <option value="Pilih">Pilih</option>
              <option
                v-for="ukuran in sizeList"
                :key="ukuran"
                :value="ukuran"
              >
                {{ ukuran }}
              </option>
            </select>
          </div>
          <div class="inputContainer">
            <label>Quantity</label>
            <div class="container">
              <input type="button" value="-" @click="decQty" />
              <input type="number" :value="qty" readonly />
              <input type="button" value="+" @click="incQty" />
            </div>
          </div>
          <p>if you want a custom product, please kindly tell us here:</p>
          <input
            :value="req"
            type="text"
            placeholder="e.g ...."
            class="size"
            @change="addReq"
          />
          <div class="inputContainer">
            <label>Shipping Method</label>
            <label>
              <input
                type="radio"
                name="pack"
                :checked="packing === 'Normal'"
                @click="changePacking('Normal')"
              />
              Truck
            </label>
            <label>
              <input
                type="radio"
                name="pack"
                :checked="packing === 'Bubble Wrap'"
                @click="changePacking('Bubble Wrap')"
              />
              Container
            </label>
            <label>
              <input
                type="radio"
                name="pack"
                :checked="packing === 'Kotak Kayu'"
                @click="changePacking('Kotak Kayu')"
              />
              Car
            </label>
          </div>
          <input
            type="button"
            value="Add to Cart"
            class="inputButton"
            @click="addCart"
          />
          <input
            type="button"
            value="Buy Now!"
            class="inputButton"
            @click="buyDetail"
          />
        </div>
        <div class="info"></div>
      </div>
    </section>

    <header>
      <nav>
        <h2> <span>Collections</span></h2>
        <ul>
          <li>Home</li>
          <li>Collections</li>
          <li>Brands</li>
          <li>Sale</li>
          <li class="cartButton" @click="showCart = true">
            Cart({{ totalQty }})
          </li>
        </ul>
      </nav>
    </header>

    <main>
      <h2>Product <span>Sale</span></h2>
      <div class="productItems">
        <div v-for="shoe in shoes" :key="shoe.id" class="item">
          <img :src="shoe.img" :alt="shoe.name" />
          <h2>{{ shoe.name }}</h2>
          <h3>{{ shoe.priceThrough }}</h3>
          <h3>Rp. {{ shoe.price }},-</h3>
          <button @click="changeDetails(shoe.id)">Details</button>
        </div>
      </div>
    </main>

    <footer>
      <div class="list">
        <ul>
          <li>Address</li>
          <li>Jl. sudirman 32</li>
          <li>brand@gmail.com</li>
          <li>(021) 2552-xxxx</li>
        </ul>
        <ul>
          <li>Collection</li>
          <li>Sneakers</li>
          <li>Shoes</li>
          <li>Slip on</li>
          <li>Boots</li>
        </ul>
        <ul>
          <li>Pages</li>
          <li>Home</li>
          <li>Collections</li>
          <li>Brands</li>
          <li>Sale</li>
        </ul>
      </div>
      <p>
        Copyright &copy; 2022, Make with &hearts; by <span>Jason</span>
      </p>
    </footer>
  </div>
</template>

<style>
@import './assets/shoes-store.css';
</style>
