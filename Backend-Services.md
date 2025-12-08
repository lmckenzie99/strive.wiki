# Backend Services
Detail the configuration and usage of various services integrated into $trive.

## Authentication
### Configuration
- Firebase Authentication implementation
- Email/password authentication method
- User session management
- Secure token handling

### Usage
- User registration and login
- Session persistence
- Secure route protection
- Profile data management

## Cloud Functions

### handleCashOutPlinko
Processes Plinko game cashouts for $trive users
- Updates user $trive token balance
- Records betting statistics
- Tracks financial literacy game engagement
- CORS enabled for web integration

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});

exports.handleCashOutPlinko = functions.https.onRequest(async (req, res) => {
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Plinko cashout endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, betsPlaced, totalBetAmount } = req.body;
             
            /* Add detailed logging
               Check Firebase Console logs for values
            console.log('Plinko Cashout Request Values:', {
                uid: uid,
                finalBalance: finalBalance,
                betsPlaced: betsPlaced,
                totalBetAmount: totalBetAmount,
                valueTypes: {
                    finalBalance: typeof finalBalance,
                    betsPlaced: typeof betsPlaced,
                    totalBetAmount: typeof totalBetAmount
                }
            });*/
            
            if (!uid || finalBalance === undefined) {
                throw new Error('Missing required parameters');
            }

            await admin.firestore().collection('users').doc(uid).update({
                strive_tokens: admin.firestore.FieldValue.increment(finalBalance),
                has_cashed_out_plinko: true,
                bets_placed: admin.firestore.FieldValue.increment(betsPlaced),
                total_bet_amount: admin.firestore.FieldValue.increment(totalBetAmount)
            });

            res.status(200).json({ success: true });
            
        } catch (error) {
            console.error('Plinko cashout error:', error);
            res.status(500).json({ error: 'Failed to process Plinko cashout' });
        }
    });
});
```

### handleCashout (Blackjack)
Manages Blackjack game cashouts for $trive users
- Updates user $trive token balance
- Tracks betting history and decision-making patterns
- Provides data for financial literacy insights
- CORS enabled for web integration

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});

exports.handleCashout = functions.https.onRequest(async (req, res) => {
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Cashout endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, betsPlaced, totalBetAmount } = req.body;
            
            if (!uid || finalBalance === undefined) {
                throw new Error('Missing required parameters');
            }

            await admin.firestore().collection('users').doc(uid).update({
                strive_tokens: admin.firestore.FieldValue.increment(finalBalance),
                has_cashed_out: true,
                bets_placed: admin.firestore.FieldValue.increment(betsPlaced),
                total_bet_amount: admin.firestore.FieldValue.increment(totalBetAmount)
            });

            res.status(200).json({ success: true });
            
        } catch (error) {
            console.error('Cashout error:', error);
            res.status(500).json({ error: 'Failed to process cashout' });
        }
    });
});
```

### updateUserVault
Handles vault deposits for $trive users
- Updates $trive token balances
- Manages savings vault values
- Teaches saving habits through gamification
- Includes error logging

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});
// To avoid deployment errors, do not call admin.initializeApp() in your code

exports.updateUserVault = functions.https.onRequest(async (req, res) => {
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Vault update endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, vaultValue } = req.body;
            console.log('Received parameters:', { uid, finalBalance, vaultValue });

            if (!uid || finalBalance === undefined || vaultValue === undefined) {
                console.error('Missing required parameters');
                throw new Error('Missing required parameters');
            }

            const userRef = admin.firestore().collection('users').doc(uid);
            console.log('Updating user document:', userRef.path);

            await userRef.update({
                strive_tokens: finalBalance,
                vault_value: vaultValue
            });

            console.log('User document updated successfully');
            res.status(200).json({ success: true });

        } catch (error) {
            console.error('Vault update error:', error);
            res.status(500).json({ error: 'Failed to update vault' });
        }
    });
});
```

## Web Hosting
- GitHub Pages Configuration for Blackjack and Vault
- Netlify Configuration for Plinko
- CORS Configuration

## Database Security
### Security Rules
- User-level data protection
- Write validation
- Read access control
- Authentication requirements
- Privacy protection for financial learning data

## Metrics/Analytics
### Firebase Analytics Integration
- User activity tracking
- Game performance monitoring
- Learning module completion rates
- Feature usage statistics
- Error rate tracking

### Data Collection
- Step completion and conversion tracking
- Game participation rates for financial literacy games
- $trive token transaction monitoring
- User engagement with educational content
- Financial decision-making pattern analysis
- Savings behavior tracking through vault usage
```