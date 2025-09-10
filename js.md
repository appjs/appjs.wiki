// Robux Generator Application JavaScript
// Updated to work with PHP backend

let currentStep = 1;
const totalSteps = 3;
let userId = null;
let selectedUser = null;
const defaultAvatar = "https://cdn.jsdelivr.net/gh/monorolls/sas@main/HBaO44H.png";
let searchTimeout = null;

// API base URL - adjust this based on your deployment
const API_BASE = './api/';

document.addEventListener('DOMContentLoaded', function() {
    const usernameInput = document.getElementById('username');
    const searchResults = document.getElementById('search-results');
    const searchLoading = document.getElementById('search-loading');
    const continueBtn = document.getElementById('continue-btn');
    const step2ContinueBtn = document.getElementById('step2-continue');
    const selectedProfile = document.getElementById('selected-profile');
    
    // Handle search input with debouncing
    usernameInput.addEventListener('input', function() {
        const query = this.value.trim();
        
        // Clear previous timeout
        if (searchTimeout) {
            clearTimeout(searchTimeout);
        }
        
        if (query.length < 2) {
            searchResults.classList.remove('show');
            searchLoading.classList.remove('show');
            return;
        }
        
        // Show loading indicator
        searchLoading.classList.add('show');
        searchResults.classList.remove('show');
        
        // Debounce search for 500ms
        searchTimeout = setTimeout(() => {
            searchUsers(query);
        }, 500);
    });

    // Hide search results when clicking outside
    document.addEventListener('click', function(event) {
        if (!event.target.closest('.search-container')) {
            searchResults.classList.remove('show');
        }
    });

    // Handle continue button click
    continueBtn.addEventListener('click', function() {
        if (selectedUser) {
            nextStep();
        }
    });

    // Handle step 2 continue button click
    step2ContinueBtn.addEventListener('click', function() {
        processStep2();
    });
});

// Function to search users using PHP backend
async function searchUsers(query) {
    try {
        const response = await fetch(`${API_BASE}search_users.php?keyword=${encodeURIComponent(query)}&limit=10`);
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const result = await response.json();
        
        if (!result.success) {
            throw new Error(result.error || 'Search failed');
        }
        
        displaySearchResults(result.data);
    } catch (error) {
        console.error('Search error:', error);
        // On error, show default profile
        showDefaultProfile(query);
    } finally {
        // Hide loading indicator
        document.getElementById('search-loading').classList.remove('show');
    }
}

// Function to display search results
async function displaySearchResults(users) {
    const searchResults = document.getElementById('search-results');
    searchResults.innerHTML = '';
    
    if (users && users.length > 0) {
        for (const user of users) {
            const avatarUrl = await getUserAvatar(user.id);
            
            const resultItem = document.createElement('div');
            resultItem.className = 'search-result';
            resultItem.innerHTML = `
                <img src="${avatarUrl}" alt="${user.displayName}" class="search-result-avatar">
                <div class="search-result-info">
                    <div class="search-result-name">
                        ${user.displayName}
                        ${user.hasVerifiedBadge ? '<i class="fas fa-check-circle verified-badge"></i>' : ''}
                    </div>
                    <div class="search-result-username">@${user.name}</div>
                </div>
            `;
            
            resultItem.addEventListener('click', () => {
                selectUser(user, avatarUrl);
            });
            
            searchResults.appendChild(resultItem);
        }
        
        searchResults.classList.add('show');
    } else {
        // If no results found, show default profile
        showDefaultProfile(query);
    }
}

// Function to get user avatar using PHP backend
async function getUserAvatar(userId) {
    try {
        const response = await fetch(`${API_BASE}get_avatar.php?userId=${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const result = await response.json();
        
        if (result.success && result.data.avatarUrl) {
            return result.data.avatarUrl;
        }
        
        return defaultAvatar;
    } catch (error) {
        console.error('Avatar fetch error:', error);
        return defaultAvatar;
    }
}

// Function to show default profile when search fails
function showDefaultProfile(query) {
    const searchResults = document.getElementById('search-results');
    searchResults.innerHTML = '';
    
    const defaultUser = {
        id: 0,
        name: query,
        displayName: query,
        hasVerifiedBadge: false
    };
    
    const resultItem = document.createElement('div');
    resultItem.className = 'search-result';
    resultItem.innerHTML = `
        <img src="${defaultAvatar}" alt="${query}" class="search-result-avatar">
        <div class="search-result-info">
            <div class="search-result-name">${query}</div>
            <div class="search-result-username">@${query}</div>
        </div>
    `;
    
    resultItem.addEventListener('click', () => {
        selectUser(defaultUser, defaultAvatar);
    });
    
    searchResults.appendChild(resultItem);
    searchResults.classList.add('show');
}

// Function to select a user
function selectUser(user, avatarUrl) {
    selectedUser = user;
    userId = user.id;
    
    // Update selected profile display
    const selectedProfile = document.getElementById('selected-profile');
    const selectedAvatar = document.getElementById('selected-avatar');
    const selectedDisplayName = document.getElementById('selected-display-name');
    
    selectedAvatar.src = avatarUrl;
    selectedDisplayName.textContent = user.displayName;
    selectedProfile.style.display = 'flex';
    
    // Hide search results
    document.getElementById('search-results').classList.remove('show');
    
    // Clear search input
    document.getElementById('username').value = user.displayName;
    
    // Enable continue button
    document.getElementById('continue-btn').disabled = false;
    
    // Update user profile in steps 2 and 3
    updateUserProfile(user, avatarUrl);
}

// Function to proceed to next step
function nextStep() {
    if (currentStep < totalSteps) {
        proceedToNextStep();
    }
}

function proceedToNextStep() {
    document.getElementById(`step${currentStep}`).classList.remove('active');
    document.getElementById(`step${currentStep}-indicator`).classList.remove('active');
    
    currentStep++;
    
    document.getElementById(`step${currentStep}`).classList.add('active');
    document.getElementById(`step${currentStep}-indicator`).classList.add('active');
    
    if (currentStep > 1) {
        document.getElementById(`step${currentStep-1}-indicator`).classList.add('completed');
    }
    
    if (currentStep === 3) {
        updateVerificationMessage();
    }
}

// Function to process step 2 selections
async function processStep2() {
    if (!selectedUser) {
        alert('Please select a user first');
        return;
    }
    
    const gameOption = document.querySelector('input[name="robux-option"]:checked').value;
    const tierOption = document.querySelector('input[name="robux-tier"]:checked').value;
    
    // Show processing overlay
    const processingOverlay = document.getElementById('processing-overlay');
    processingOverlay.classList.add('show');
    
    try {
        const response = await fetch(`${API_BASE}process_options.php`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                username: selectedUser.displayName,
                userId: selectedUser.id,
                gameOption: gameOption,
                tierOption: tierOption
            })
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const result = await response.json();
        
        if (!result.success) {
            throw new Error(result.error || 'Processing failed');
        }
        
        // Simulate processing delay
        setTimeout(() => {
            processingOverlay.classList.remove('show');
            proceedToNextStep();
        }, 2000);
        
    } catch (error) {
        console.error('Processing error:', error);
        processingOverlay.classList.remove('show');
        alert('Failed to process your selection. Please try again.');
    }
}

// Function to go to previous step
function prevStep() {
    if (currentStep > 1) {
        document.getElementById(`step${currentStep}`).classList.remove('active');
        document.getElementById(`step${currentStep}-indicator`).classList.remove('active');
        document.getElementById(`step${currentStep}-indicator`).classList.remove('completed');
        
        currentStep--;
        
        document.getElementById(`step${currentStep}`).classList.add('active');
        document.getElementById(`step${currentStep}-indicator`).classList.add('active');
    }
}

// Function to update verification message
function updateVerificationMessage() {
    const username = selectedUser ? selectedUser.displayName : 'User';
    const tier = document.querySelector('input[name="robux-tier"]:checked').value;
    const amount = tier === 'over' ? '350K' : '50K';
    
    document.getElementById('verify-username').textContent = username;
    document.getElementById('verify-robux-amount').textContent = `${amount} Robux`;
}

// Function to update user profile in steps 2 and 3
function updateUserProfile(userData, avatarUrl) {
    // Update step 2
    const userAvatar = document.getElementById('user-avatar');
    const userDisplayName = document.getElementById('user-display-name');
    
    if (userAvatar && userDisplayName) {
        userAvatar.src = avatarUrl;
        userDisplayName.textContent = userData.displayName;
    }
    
    // Update step 3
    const userAvatarVerify = document.getElementById('user-avatar-verify');
    const userDisplayNameVerify = document.getElementById('user-display-name-verify');
    
    if (userAvatarVerify && userDisplayNameVerify) {
        userAvatarVerify.src = avatarUrl;
        userDisplayNameVerify.textContent = userData.displayName;
    }
}

