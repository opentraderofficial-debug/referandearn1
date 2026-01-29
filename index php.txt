<?php
// Bot configuration - SET YOUR TOKEN IN RENDER DASHBOARD ENVIRONMENT VARIABLES
define('BOT_TOKEN', getenv('BOT_TOKEN') ?: 'Place_Your_Token_Here');
define('API_URL', 'https://api.telegram.org/bot' . BOT_TOKEN . '/');
define('USERS_FILE', __DIR__ . '/users.json');
define('ERROR_LOG', __DIR__ . '/error.log');

// Ensure proper file permissions on first run
function ensureFilePermissions() {
    $files = [USERS_FILE, ERROR_LOG];
    foreach ($files as $file) {
        if (!file_exists($file)) {
            file_put_contents($file, '');
        }
        @chmod($file, 0666);
    }
}

// Error logging
function logError($message) {
    $timestamp = date('Y-m-d H:i:s');
    file_put_contents(ERROR_LOG, "[$timestamp] $message\n", FILE_APPEND);
    error_log($message); // Also log to PHP error log
}

// Data management
function loadUsers() {
    try {
        if (!file_exists(USERS_FILE)) {
            file_put_contents(USERS_FILE, json_encode([]));
        }
        $data = file_get_contents(USERS_FILE);
        if (empty($data)) {
            return [];
        }
        return json_decode($data, true) ?: [];
    } catch (Exception $e) {
        logError("Load users failed: " . $e->getMessage());
        return [];
    }
}

function saveUsers($users) {
    try {
        file_put_contents(USERS_FILE, json_encode($users, JSON_PRETTY_PRINT));
        return true;
    } catch (Exception $e) {
        logError("Save users failed: " . $e->getMessage());
        return false;
    }
}

// Message sending with inline keyboard
function sendMessage($chat_id, $text, $keyboard = null) {
    try {
        $params = [
            'chat_id' => $chat_id,
            'text' => $text,
            'parse_mode' => 'HTML'
        ];
        
        if ($keyboard) {
            $params['reply_markup'] = json_encode([
                'inline_keyboard' => $keyboard
            ]);
        }
        
        $url = API_URL . 'sendMessage?' . http_build_query($params);
        $options = [
            'http' => [
                'method' => 'GET',
                'timeout' => 5
            ]
        ];
        $context = stream_context_create($options);
        file_get_contents($url, false, $context);
        return true;
    } catch (Exception $e) {
        logError("Send message failed: " . $e->getMessage());
        return false;
    }
}

// Main keyboard
function getMainKeyboard() {
    return [
        [['text' => '💰 Earn', 'callback_data' => 'earn'], ['text' => '💳 Balance', 'callback_data' => 'balance']],
        [['text' => '🏆 Leaderboard', 'callback_data' => 'leaderboard'], ['text' => '👥 Referrals', 'callback_data' => 'referrals']],
        [['text' => '🏧 Withdraw', 'callback_data' => 'withdraw'], ['text' => '❓ Help', 'callback_data' => 'help']]
    ];
}

// Process commands and callbacks
function processUpdate($update) {
    $users = loadUsers();
    
    if (isset($update['message'])) {
        $message = $update['message'];
        $chat_id = $message['chat']['id'];
        $text = trim($message['text'] ?? '');
        
        // Create new user if doesn't exist
        if (!isset($users[$chat_id])) {
            $users[$chat_id] = [
                'balance' => 0,
                'last_earn' => 0,
                'referrals' => 0,
                'ref_code' => substr(md5($chat_id . time()), 0, 8),
                'referred_by' => null
            ];
        }
        
        if (strpos($text, '/start') === 0) {
            $ref = explode(' ', $text)[1] ?? null;
            if ($ref && !$users[$chat_id]['referred_by']) {
                foreach ($users as $id => $user) {
                    if ($user['ref_code'] === $ref && $id != $chat_id) {
                        $users[$chat_id]['referred_by'] = $id;
                        $users[$id]['referrals']++;
                        $users[$id]['balance'] += 50; // Referral bonus
                        sendMessage($id, "🎉 New referral! +50 points bonus!");
                        break;
                    }
                }
            }
            
            $msg = "Welcome to Earning Bot!\n\n";
            $msg .= "💰 <b>Earn points</b> by clicking the Earn button\n";
            $msg .= "👥 <b>Invite friends</b> using your referral code\n";
            $msg .= "🏧 <b>Withdraw</b> when you reach 100 points\n\n";
            $msg .= "Your referral code: <b><code>{$users[$chat_id]['ref_code']}</code></b>\n\n";
            $msg .= "Use the buttons below to get started!";
            
            sendMessage($chat_id, $msg, getMainKeyboard());
        }
        
        // Handle other commands if needed
        if (strpos($text, '/help') === 0) {
            $msg = "❓ <b>Help Guide</b>\n\n";
            $msg .= "💰 <b>Earn</b>: Click to get 10 points (once per minute)\n";
            $msg .= "💳 <b>Balance</b>: Check your points and referrals\n";
            $msg .= "🏆 <b>Leaderboard</b>: See top 5 earners\n";
            $msg .= "👥 <b>Referrals</b>: Get your referral link and code\n";
            $msg .= "🏧 <b>Withdraw</b>: Request payout (min 100 points)\n\n";
            $msg .= "Your referral code: <b><code>{$users[$chat_id]['ref_code']}</code></b>";
            
            sendMessage($chat_id, $msg, getMainKeyboard());
        }
        
        if (strpos($text, '/balance') === 0) {
            $msg = "💳 <b>Your Balance</b>\n\n";
            $msg .= "Points: <b>{$users[$chat_id]['balance']}</b>\n";
            $msg .= "Referrals: <b>{$users[$chat_id]['referrals']}</b>\n\n";
            $msg .= "Need <b>" . (100 - $users[$chat_id]['balance']) . "</b> more points to withdraw!";
            
            sendMessage($chat_id, $msg, getMainKeyboard());
        }
        
    } elseif (isset($update['callback_query'])) {
        $callback_query = $update['callback_query'];
        $chat_id = $callback_query['message']['chat']['id'];
        $data = $callback_query['data'];
        
        if (!isset($users[$chat_id])) {
            $users[$chat_id] = [
                'balance' => 0,
                'last_earn' => 0,
                'referrals' => 0,
                'ref_code' => substr(md5($chat_id . time()), 0, 8),
                'referred_by' => null
            ];
        }
        
        switch ($data) {
            case 'earn':
                $time_diff = time() - $users[$chat_id]['last_earn'];
                if ($time_diff < 60) {
                    $remaining = 60 - $time_diff;
                    $msg = "⏳ <b>Please wait!</b>\n\n";
                    $msg .= "You can earn again in <b>$remaining seconds</b>.\n";
                    $msg .= "Come back soon for more points! 💰";
                } else {
                    $earn = 10;
                    $users[$chat_id]['balance'] += $earn;
                    $users[$chat_id]['last_earn'] = time();
                    $msg = "✅ <b>Points Earned!</b>\n\n";
                    $msg .= "You earned: <b>$earn points</b> 💰\n";
                    $msg .= "New balance: <b>{$users[$chat_id]['balance']} points</b>\n\n";
                    $msg .= "Come back in 60 seconds for more!";
                }
                break;
                
            case 'balance':
                $msg = "💳 <b>Your Balance</b>\n\n";
                $msg .= "💰 Points: <b>{$users[$chat_id]['balance']}</b>\n";
                $msg .= "👥 Referrals: <b>{$users[$chat_id]['referrals']}</b>\n\n";
                $msg .= "🏧 Withdraw minimum: <b>100 points</b>\n";
                $msg .= "Need: <b>" . (100 - $users[$chat_id]['balance']) . "</b> more points to withdraw!";
                break;
                
            case 'leaderboard':
                $sorted = array_column($users, 'balance');
                arsort($sorted);
                $top = array_slice($sorted, 0, 5, true);
                $msg = "🏆 <b>Top Earners</b>\n\n";
                $i = 1;
                foreach ($top as $id => $bal) {
                    $short_id = substr($id, -6);
                    $msg .= "$i. User <code>$short_id</code>: <b>$bal</b> points\n";
                    $i++;
                }
                if (empty($top)) {
                    $msg .= "No users yet. Be the first! 🥇";
                }
                $msg .= "\nYour rank: ";
                $user_balance = $users[$chat_id]['balance'];
                $user_position = 1;
                foreach ($sorted as $id => $bal) {
                    if ($bal > $user_balance) {
                        $user_position++;
                    }
                    if ($id == $chat_id) {
                        break;
                    }
                }
                $msg .= "<b>#$user_position</b> with <b>$user_balance</b> points";
                break;
                
            case 'referrals':
                $bot_username = explode(':', BOT_TOKEN)[0];
                $msg = "👥 <b>Referral System</b>\n\n";
                $msg .= "Your referral code:\n<code>{$users[$chat_id]['ref_code']}</code>\n\n";
                $msg .= "Total referrals: <b>{$users[$chat_id]['referrals']}</b>\n";
                $msg .= "Referral bonus: <b>50 points</b> per friend\n\n";
                $msg .= "Invite link:\n";
                $msg .= "<code>https://t.me/$bot_username?start={$users[$chat_id]['ref_code']}</code>\n\n";
                $msg .= "Share this link with friends to earn 50 points each!";
                break;
                
            case 'withdraw':
                $min = 100;
                if ($users[$chat_id]['balance'] < $min) {
                    $msg = "🏧 <b>Withdrawal</b>\n\n";
                    $msg .= "Minimum required: <b>$min points</b>\n";
                    $msg .= "Your balance: <b>{$users[$chat_id]['balance']} points</b>\n";
                    $msg .= "Need: <b>" . ($min - $users[$chat_id]['balance']) . " more points</b>\n\n";
                    $msg .= "Keep earning and inviting friends! 💰";
                } else {
                    $amount = $users[$chat_id]['balance'];
                    $users[$chat_id]['balance'] = 0;
                    $msg = "🏧 <b>Withdrawal Requested!</b>\n\n";
                    $msg .= "Amount: <b>$amount points</b>\n";
                    $msg .= "Your balance is now: <b>0 points</b>\n\n";
                    $msg .= "✅ <b>Request submitted successfully!</b>\n";
                    $msg .= "Our team will contact you soon to process your withdrawal.\n\n";
                    $msg .= "Thank you for using our bot! 💰";
                    // In a real bot, you would add database entry for withdrawal
                    // or send notification to admin
                }
                break;
                
            case 'help':
                $msg = "❓ <b>Help Guide</b>\n\n";
                $msg .= "💰 <b>Earn</b>: Click to get 10 points (once per minute)\n";
                $msg .= "💳 <b>Balance</b>: Check your points and referrals\n";
                $msg .= "🏆 <b>Leaderboard</b>: See top 5 earners\n";
                $msg .= "👥 <b>Referrals</b>: Get your referral link and code\n";
                $msg .= "🏧 <b>Withdraw</b>: Request payout (min 100 points)\n\n";
                $msg .= "<b>How it works:</b>\n";
                $msg .= "1. Earn 10 points every minute\n";
                $msg .= "2. Invite friends with your referral code\n";
                $msg .= "3. Get 50 points for each referral\n";
                $msg .= "4. Withdraw when you reach 100 points\n\n";
                $msg .= "Start earning now! 💰";
                break;
                
            default:
                $msg = "❓ <b>Unknown command</b>\n\n";
                $msg .= "Please use the buttons below or type /help";
                break;
        }
        
        // Answer callback query (removes loading state on button)
        $callback_id = $callback_query['id'];
        $answer_url = API_URL . 'answerCallbackQuery?callback_query_id=' . $callback_id;
        @file_get_contents($answer_url);
        
        sendMessage($chat_id, $msg, getMainKeyboard());
    }
    
    // Save updated users data
    saveUsers($users);
}

// Webhook handler
function handleWebhook() {
    try {
        // Get the input data
        $content = file_get_contents("php://input");
        
        // Log incoming webhook for debugging
        if (getenv('DEBUG_MODE')) {
            $timestamp = date('Y-m-d H:i:s');
            $log_entry = "[$timestamp] Webhook received: " . $content . "\n";
            file_put_contents(__DIR__ . '/webhook.log', $log_entry, FILE_APPEND);
        }
        
        $update = json_decode($content, true);
        
        if (!$update) {
            logError("Invalid update received or empty content");
            http_response_code(400);
            return;
        }
        
        // Verify secret token if set
        $secret_token = getenv('SECRET_TOKEN');
        if ($secret_token) {
            $headers = getallheaders();
            if (!isset($headers['X-Telegram-Bot-Api-Secret-Token']) || 
                $headers['X-Telegram-Bot-Api-Secret-Token'] !== $secret_token) {
                logError("Invalid or missing secret token");
                http_response_code(403);
                return;
            }
        }
        
        // Process the update
        processUpdate($update);
        
        // Send success response
        http_response_code(200);
        header('Content-Type: application/json');
        echo json_encode(['status' => 'ok', 'message' => 'Update processed']);
        
    } catch (Exception $e) {
        logError("Webhook error: " . $e->getMessage());
        http_response_code(500);
        header('Content-Type: application/json');
        echo json_encode(['status' => 'error', 'message' => $e->getMessage()]);
    }
}

// Set or delete webhook (admin functions)
function setWebhook($url) {
    try {
        $secret_token = getenv('SECRET_TOKEN') ?: bin2hex(random_bytes(16));
        $params = [
            'url' => $url,
            'secret_token' => $secret_token,
            'drop_pending_updates' => true
        ];
        
        $options = [
            'http' => [
                'method' => 'GET',
                'timeout' => 10
            ]
        ];
        $context = stream_context_create($options);
        $result = file_get_contents(API_URL . 'setWebhook?' . http_build_query($params), false, $context);
        
        if ($result === FALSE) {
            return ['ok' => false, 'error' => 'Failed to connect to Telegram API'];
        }
        
        return json_decode($result, true);
    } catch (Exception $e) {
        return ['ok' => false, 'error' => $e->getMessage()];
    }
}

function deleteWebhook() {
    try {
        $params = [
            'drop_pending_updates' => true
        ];
        
        $options = [
            'http' => [
                'method' => 'GET',
                'timeout' => 10
            ]
        ];
        $context = stream_context_create($options);
        $result = file_get_contents(API_URL . 'deleteWebhook?' . http_build_query($params), false, $context);
        
        if ($result === FALSE) {
            return ['ok' => false, 'error' => 'Failed to connect to Telegram API'];
        }
        
        return json_decode($result, true);
    } catch (Exception $e) {
        return ['ok' => false, 'error' => $e->getMessage()];
    }
}

function getWebhookInfo() {
    try {
        $options = [
            'http' => [
                'method' => 'GET',
                'timeout' => 10
            ]
        ];
        $context = stream_context_create($options);
        $result = file_get_contents(API_URL . 'getWebhookInfo', false, $context);
        
        if ($result === FALSE) {
            return ['ok' => false, 'error' => 'Failed to connect to Telegram API'];
        }
        
        return json_decode($result, true);
    } catch (Exception $e) {
        return ['ok' => false, 'error' => $e->getMessage()];
    }
}

// Main entry point
ensureFilePermissions();

// Get current URL for webhook setting
$current_url = (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on' ? "https" : "http") . "://$_SERVER[HTTP_HOST]$_SERVER[REQUEST_URI]";
$base_url = str_replace($_SERVER['REQUEST_URI'], '', $current_url);

// Handle different routes
$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$method = $_SERVER['REQUEST_METHOD'];

// Home page or health check
if ($method === 'GET' && $path === '/') {
    $users = loadUsers();
    $total_users = count($users);
    $bot_token_set = (BOT_TOKEN && BOT_TOKEN !== 'Place_Your_Token_Here');
    
    echo "<!DOCTYPE html>
    <html>
    <head>
        <title>Telegram Bot Webhook</title>
        <meta name='viewport' content='width=device-width, initial-scale=1'>
        <style>
            body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; }
            .container { background: #f5f5f5; border-radius: 10px; padding: 30px; margin-top: 20px; }
            .status { padding: 15px; border-radius: 5px; margin: 10px 0; }
            .success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
            .warning { background: #fff3cd; color: #856404; border: 1px solid #ffeaa7; }
            .danger { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
            .info { background: #d1ecf1; color: #0c5460; border: 1px solid #bee5eb; }
            .btn { display: inline-block; padding: 10px 20px; background: #007bff; color: white; 
                   text-decoration: none; border-radius: 5px; margin: 5px; }
            .btn:hover { background: #0056b3; }
            .btn-success { background: #28a745; }
            .btn-success:hover { background: #1e7e34; }
            .btn-danger { background: #dc3545; }
            .btn-danger:hover { background: #bd2130; }
            code { background: #e9ecef; padding: 2px 5px; border-radius: 3px; }
        </style>
    </head>
    <body>
        <h1>🤖 Telegram Bot Webhook Server</h1>
        
        <div class='container'>
            <h2>📊 Bot Status</h2>
            
            <div class='status " . ($bot_token_set ? 'success' : 'danger') . "'>
                <strong>Bot Token:</strong> " . ($bot_token_set ? '✅ Set' : '❌ Not Set') . "
            </div>
            
            <div class='status info'>
                <strong>Total Users:</strong> $total_users
            </div>
            
            <div class='status info'>
                <strong>Server URL:</strong> <code>$base_url</code>
            </div>
            
            <h2>⚙️ Webhook Management</h2>
            
            <p>
                <a href='/setwebhook?url=$base_url' class='btn btn-success'>🔗 Set Webhook</a>
                <a href='/deletewebhook' class='btn btn-danger'>🗑️ Delete Webhook</a>
                <a href='/webhookinfo' class='btn'>📋 Webhook Info</a>
            </p>
            
            <h2>📝 Instructions</h2>
            <ol>
                <li>Set your <code>BOT_TOKEN</code> in Render environment variables</li>
                <li>Click 'Set Webhook' to register your webhook with Telegram</li>
                <li>Start your bot on Telegram with <code>/start</code> command</li>
            </ol>
            
            <h2>🔧 Manual Webhook Setup</h2>
            <p>Use this URL in Telegram API:</p>
            <code>$base_url</code>
        </div>
        
        <p style='margin-top: 30px; text-align: center; color: #666;'>
            Bot is running on Render.com with webhook method
        </p>
    </body>
    </html>";
    
} elseif ($method === 'POST' && $path === '/') {
    // Main webhook endpoint
    handleWebhook();
    
} elseif ($method === 'GET') {
    // Admin routes
    switch ($path) {
        case '/setwebhook':
            if (!isset($_GET['url'])) {
                $current_url = $base_url;
                $result = setWebhook($current_url);
            } else {
                $result = setWebhook($_GET['url']);
            }
            
            header('Content-Type: application/json');
            echo json_encode($result, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
            break;
            
        case '/deletewebhook':
            $result = deleteWebhook();
            header('Content-Type: application/json');
            echo json_encode($result, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
            break;
            
        case '/webhookinfo':
            $result = getWebhookInfo();
            header('Content-Type: application/json');
            echo json_encode($result, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
            break;
            
        case '/status':
            $users = loadUsers();
            $total_users = count($users);
            $active_users = 0;
            $total_points = 0;
            
            foreach ($users as $user) {
                $total_points += $user['balance'];
                if ($user['balance'] > 0 || $user['referrals'] > 0) {
                    $active_users++;
                }
            }
            
            $status = [
                'status' => 'online',
                'timestamp' => date('Y-m-d H:i:s'),
                'bot_token_set' => (BOT_TOKEN && BOT_TOKEN !== 'Place_Your_Token_Here'),
                'users' => [
                    'total' => $total_users,
                    'active' => $active_users
                ],
                'points' => [
                    'total' => $total_points,
                    'average_per_user' => $total_users > 0 ? round($total_points / $total_users, 2) : 0
                ],
                'files' => [
                    'users_json_exists' => file_exists(USERS_FILE),
                    'users_json_size' => file_exists(USERS_FILE) ? filesize(USERS_FILE) : 0,
                    'error_log_exists' => file_exists(ERROR_LOG),
                    'error_log_size' => file_exists(ERROR_LOG) ? filesize(ERROR_LOG) : 0
                ]
            ];
            
            header('Content-Type: application/json');
            echo json_encode($status, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
            break;
            
        case '/health':
            // Simple health check for Render
            header('Content-Type: application/json');
            echo json_encode(['status' => 'ok', 'timestamp' => date('Y-m-d H:i:s')]);
            break;
            
        case '/debug':
            // Debug info (only in development)
            if (getenv('DEBUG_MODE')) {
                $debug_info = [
                    'server' => $_SERVER,
                    'get' => $_GET,
                    'post' => $_POST,
                    'headers' => getallheaders(),
                    'env_bot_token' => getenv('BOT_TOKEN') ? substr(getenv('BOT_TOKEN'), 0, 10) . '...' : 'Not set',
                    'defined_bot_token' => BOT_TOKEN ? substr(BOT_TOKEN, 0, 10) . '...' : 'Not set'
                ];
                
                header('Content-Type: application/json');
                echo json_encode($debug_info, JSON_PRETTY_PRINT);
            } else {
                http_response_code(404);
                echo "Not Found";
            }
            break;
            
        default:
            // Handle other GET requests (like for webhook verification)
            if (isset($_GET['test'])) {
                echo "Bot is running! Test parameter received.";
            } else {
                // Redirect to home page for unknown GET requests
                header("Location: $base_url");
            }
            break;
    }
    
} else {
    // Method not allowed
    http_response_code(405);
    header('Content-Type: application/json');
    echo json_encode(['error' => 'Method not allowed']);
}
?>