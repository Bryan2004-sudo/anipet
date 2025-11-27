
package com.example.anipet

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.Button
import androidx.compose.material.Card
import androidx.compose.material.DropdownMenu
import androidx.compose.material.DropdownMenuItem
import androidx.compose.material.Icon
import androidx.compose.material.IconButton
import androidx.compose.material.MaterialTheme
import androidx.compose.material.OutlinedButton
import androidx.compose.material.OutlinedTextField
import androidx.compose.material.Surface
import androidx.compose.material.Text
import androidx.compose.material.TextButton
import androidx.compose.material.TopAppBar
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.KeyboardArrowDown
import androidx.compose.material.icons.filled.ShoppingCart
import androidx.compose.material.icons.outlined.ChatBubbleOutline
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController

data class Product(val id: Int, val name: String, val price: String, val category: String, val imageRes: Int)

val sampleProducts = listOf(
    Product(1, "Fluffy Persian Kitten", "₱8,500", "Cats", android.R.drawable.ic_menu_report_image),
    Product(2, "Golden Retriever Puppy", "₱15,000", "Dogs", android.R.drawable.ic_menu_report_image),
    Product(3, "Green Parrot", "₱4,200", "Parrot", android.R.drawable.ic_menu_report_image),
    Product(4, "Siamese Kitten", "₱7,200", "Cats", android.R.drawable.ic_menu_report_image),
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            AnipetApp()
        }
    }
}

@Composable
fun AnipetApp() {
    val navController = rememberNavController()
    MaterialTheme {
        Surface(modifier = Modifier.fillMaxSize()) {
            NavHost(navController = navController, startDestination = "login") {
                composable("login") { LoginScreen(navController) }
                composable("home") { HomeScreen(navController) }
                composable("productList/{category}") { backStackEntry ->
                    val category = backStackEntry.arguments?.getString("category") ?: "All"
                    ProductListScreen(navController, category)
                }
                composable("productDetail/{productId}") { backStackEntry ->
                    val id = backStackEntry.arguments?.getString("productId")?.toIntOrNull() ?: 1
                    val product = sampleProducts.firstOrNull { it.id == id } ?: sampleProducts[0]
                    ProductDetailScreen(navController, product)
                }
                composable("chat/{sellerName}") { backStackEntry ->
                    val seller = backStackEntry.arguments?.getString("sellerName") ?: "Seller"
                    ChatScreen(navController, seller)
                }
            }
        }
    }
}

@Composable
fun LoginScreen(navController: NavHostController) {
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var accountType by remember { mutableStateOf("Buyer") }

    Box(modifier = Modifier.fillMaxSize().padding(24.dp)) {
        Column(modifier = Modifier.align(Alignment.Center)) {
            Text("Anipet", fontSize = 36.sp, fontWeight = FontWeight.Bold)
            Spacer(Modifier.height(16.dp))
            OutlinedTextField(value = email, onValueChange = { email = it }, label = { Text("Email") }, modifier = Modifier.fillMaxWidth())
            Spacer(Modifier.height(8.dp))
            OutlinedTextField(value = password, onValueChange = { password = it }, label = { Text("Password") }, modifier = Modifier.fillMaxWidth())
            Spacer(Modifier.height(8.dp))

            Row(verticalAlignment = Alignment.CenterVertically) {
                Text("Account type:", modifier = Modifier.padding(end = 8.dp))
                DropdownMenuAccountType(selected = accountType, onSelected = { accountType = it })
            }

            Spacer(Modifier.height(16.dp))
            Button(onClick = { navController.navigate("home") }, modifier = Modifier.fillMaxWidth()) {
                Text("Log in")
            }

            Spacer(Modifier.height(8.dp))
            TextButton(onClick = { navController.navigate("home") }) {
                Text("Continue as Guest")
            }
        }
    }
}

@Composable
fun DropdownMenuAccountType(selected: String, onSelected: (String) -> Unit) {
    var expanded by remember { mutableStateOf(false) }
    Box {
        Row(modifier = Modifier
            .clickable { expanded = true }
            .background(MaterialTheme.colors.surface, RoundedCornerShape(6.dp))
            .padding(8.dp)
        ) {
            Text(selected)
            Icon(Icons.Default.KeyboardArrowDown, contentDescription = null, modifier = Modifier.size(20.dp))
        }
        DropdownMenu(expanded = expanded, onDismissRequest = { expanded = false }) {
            DropdownMenuItem(onClick = { onSelected("Buyer"); expanded = false }) { Text("Buyer") }
            DropdownMenuItem(onClick = { onSelected("Seller"); expanded = false }) { Text("Seller") }
            DropdownMenuItem(onClick = { onSelected("Both"); expanded = false }) { Text("Buyer & Seller") }
        }
    }
}

@Composable
fun HomeScreen(navController: NavHostController) {
    var selectedCategory by remember { mutableStateOf("All") }
    val categories = listOf("All", "Cats", "Dogs", "Parrot")

    Column(modifier = Modifier.fillMaxSize()) {
        TopAppBar(title = { Text("Anipet Marketplace") }, actions = {
            IconButton(onClick = { }) { Icon(Icons.Default.ShoppingCart, contentDescription = "Cart") }
            IconButton(onClick = { navController.navigate("chat/Support") }) { Icon(Icons.Outlined.ChatBubbleOutline, contentDescription = "Chat") }
        })

        Row(modifier = Modifier.padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
            Text("Categories:", modifier = Modifier.padding(end = 8.dp))
            var expanded by remember { mutableStateOf(false) }
            Box {
                Row(modifier = Modifier
                    .clickable { expanded = true }
                    .background(MaterialTheme.colors.surface, RoundedCornerShape(8.dp))
                    .padding(8.dp)) {
                    Text(selectedCategory)
                    Icon(Icons.Default.KeyboardArrowDown, contentDescription = null)
                }
                DropdownMenu(expanded = expanded, onDismissRequest = { expanded = false }) {
                    categories.forEach { cat ->
                        DropdownMenuItem(onClick = { selectedCategory = cat; expanded = false; navController.navigate("productList/$cat") }) {
                            Text(cat)
                        }
                    }
                }
            }
        }

        Text("Featured Pets", modifier = Modifier.padding(start = 16.dp, top = 8.dp), fontWeight = FontWeight.SemiBold)
        LazyColumn(modifier = Modifier.fillMaxSize(), contentPadding = PaddingValues(12.dp)) {
            items(sampleProducts) { product ->
                ProductCard(product = product, onClick = { navController.navigate("productDetail/${product.id}") })
            }
        }
    }
}

@Composable
fun ProductCard(product: Product, onClick: () -> Unit) {
    Card(modifier = Modifier
        .fillMaxWidth()
        .padding(8.dp)
        .clickable { onClick() }, elevation = 4.dp, shape = RoundedCornerShape(12.dp)) {
        Row(modifier = Modifier.padding(12.dp)) {
            Box(modifier = Modifier.size(80.dp).clip(RoundedCornerShape(8.dp)).background(MaterialTheme.colors.onSurface.copy(alpha = 0.1f))) {
                Image(painter = painterResource(id = product.imageRes), contentDescription = null, modifier = Modifier.fillMaxSize(), contentScale = ContentScale.Crop)
            }
            Spacer(Modifier.width(12.dp))
            Column(modifier = Modifier.weight(1f)) {
                Text(product.name, fontWeight = FontWeight.Bold, maxLines = 2, overflow = TextOverflow.Ellipsis)
                Text(product.category, style = MaterialTheme.typography.caption)
                Spacer(Modifier.height(8.dp))
                Text(product.price, fontWeight = FontWeight.SemiBold)
            }
            Button(onClick = { }, modifier = Modifier.align(Alignment.CenterVertically)) {
                Text("Adopt")
            }
        }
    }
}

@Composable
fun ProductListScreen(navController: NavHostController, category: String) {
    val list = if (category == "All") sampleProducts else sampleProducts.filter { it.category.equals(category, ignoreCase = true) }
    Column(modifier = Modifier.fillMaxSize()) {
        TopAppBar(title = { Text(category) }, navigationIcon = {
            IconButton(onClick = { navController.navigateUp() }) { Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back") }
        })
        LazyColumn(contentPadding = PaddingValues(12.dp)) {
            items(list) { product ->
                ProductCard(product = product, onClick = { navController.navigate("productDetail/${product.id}") })
            }
        }
    }
}

@Composable
fun ProductDetailScreen(navController: NavHostController, product: Product) {
    Column(modifier = Modifier.fillMaxSize()) {
        TopAppBar(title = { Text(product.name) }, navigationIcon = {
            IconButton(onClick = { navController.navigateUp() }) { Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back") }
        })

        Column(modifier = Modifier.padding(16.dp)) {
            Box(modifier = Modifier
                .height(220.dp)
                .fillMaxWidth()
                .clip(RoundedCornerShape(12.dp))
                .background(MaterialTheme.colors.onSurface.copy(alpha = 0.08f)), contentAlignment = Alignment.Center) {
                Image(painter = painterResource(id = product.imageRes), contentDescription = null, modifier = Modifier.fillMaxSize(), contentScale = ContentScale.Crop)
            }
            Spacer(Modifier.height(12.dp))
            Text(product.name, fontSize = 22.sp, fontWeight = FontWeight.Bold)
            Text(product.category, style = MaterialTheme.typography.caption)
            Spacer(Modifier.height(8.dp))
            Text(product.price, fontWeight = FontWeight.Bold, fontSize = 18.sp)

            Spacer(Modifier.height(16.dp))
            Text("About", fontWeight = FontWeight.SemiBold)
            Text("This is a demo pet listing used to showcase UI only. Details, seller info, and transactions are placeholders.")

            Spacer(Modifier.height(20.dp))
            Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                Button(onClick = { }, modifier = Modifier.weight(1f)) {
                    Text("Adopt")
                }
                OutlinedButton(onClick = { navController.navigate("chat/Seller${product.id}") }, modifier = Modifier.weight(1f)) {
                    Icon(Icons.Outlined.ChatBubbleOutline, contentDescription = null)
                    Spacer(Modifier.width(8.dp))
                    Text("Chat")
                }
            }
        }
    }
}

@Composable
fun ChatScreen(navController: NavHostController, sellerName: String) {
    var message by remember { mutableStateOf("") }
    Column(modifier = Modifier.fillMaxSize()) {
        TopAppBar(title = { Text("Chat with $sellerName") }, navigationIcon = {
            IconButton(onClick = { navController.navigateUp() }) { Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back") }
        })
        Column(modifier = Modifier.fillMaxSize().padding(12.dp)) {
            LazyColumn(modifier = Modifier.weight(1f)) {
                item {
                    ChatBubble(text = "Hi! Is this pet still available?", isMine = false)
                    ChatBubble(text = "Yes, still available. When would you like to see it?", isMine = true)
                }
            }
            Row(modifier = Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
                OutlinedTextField(value = message, onValueChange = { message = it }, modifier = Modifier.weight(1f), placeholder = { Text("Type a message (UI-only)") })
                Spacer(Modifier.width(8.dp))
                Button(onClick = { message = "" }) { Text("Send") }
            }
        }
    }
}

@Composable
fun ChatBubble(text: String, isMine: Boolean) {
    Row(modifier = Modifier.fillMaxWidth(), horizontalArrangement = if (isMine) Arrangement.End else Arrangement.Start) {
        Box(modifier = Modifier
            .padding(6.dp)
            .background(if (isMine) MaterialTheme.colors.primary else MaterialTheme.colors.surface, RoundedCornerShape(12.dp))
            .padding(12.dp)) {
            Text(text, color = if (isMine) MaterialTheme.colors.onPrimary else MaterialTheme.colors.onSurface)
        }
    }
}
