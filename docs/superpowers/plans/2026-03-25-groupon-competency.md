# Groupon Competency Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a job leveling tool for Groupon IT roles, forked from `~/competency-framework/`, with weighted competency rubrics, self + manager assessments, gap analysis, and PDF/CSV exports.

**Architecture:** Flask/SQLite backend with two HTML/JS frontends (participant and admin). Core scoring logic lives in a dedicated `scoring.py` module, isolated from Flask for testability. All competency definitions and weights live in `rubrics.json` — never hardcoded in Python.

**Tech Stack:** Python 3, Flask 2.3, SQLite, bcrypt, pandas, ReportLab, vanilla JS, pytest

---

## File Map

| File | Status | Responsibility |
|---|---|---|
| `rubrics.json` | Create | Competency definitions, weights per role, behavioral descriptors, score bands |
| `scoring.py` | Create | `compute_weighted_total()`, `get_level_recommendation()`, `generate_narrative()` |
| `app.py` | Fork + rewrite | Flask app, routes, DB init — import from `scoring.py` |
| `templates/participant.html` | Fork + adapt | Self-assessment and manager assessment UI |
| `templates/admin.html` | Fork + extend | Admin dashboard, gap analysis view |
| `static/participant.js` | Fork + adapt | Participant UI logic |
| `static/admin.js` | Fork + extend | Admin UI logic including gap analysis |
| `static/participant-styles.css` | Fork | Carry over as-is |
| `static/admin-styles.css` | Fork | Carry over as-is |
| `requirements.txt` | Fork | Same dependencies as source |
| `launch_flask_app.sh` | Fork | Same launch pattern |
| `tests/test_scoring.py` | Create | Unit tests for scoring module |
| `tests/test_api.py` | Create | Integration tests for all API routes |

---

## Task 1: Scaffold the project

**Files:**
- Create: `projects/groupon-competency/` (directory structure)
- Fork from: `~/competency-framework/`

- [ ] **Step 1: Create project directory and copy source files**

```bash
mkdir -p ~/Desktop/CoS/projects/groupon-competency/templates
mkdir -p ~/Desktop/CoS/projects/groupon-competency/static
mkdir -p ~/Desktop/CoS/projects/groupon-competency/tests

# Copy what we'll keep and adapt
cp ~/competency-framework/requirements.txt ~/Desktop/CoS/projects/groupon-competency/
cp ~/competency-framework/launch_flask_app.sh ~/Desktop/CoS/projects/groupon-competency/
cp ~/competency-framework/templates/participant.html ~/Desktop/CoS/projects/groupon-competency/templates/
cp ~/competency-framework/templates/admin.html ~/Desktop/CoS/projects/groupon-competency/templates/
cp ~/competency-framework/static/participant.js ~/Desktop/CoS/projects/groupon-competency/static/
cp ~/competency-framework/static/admin.js ~/Desktop/CoS/projects/groupon-competency/static/
cp ~/competency-framework/static/participant-styles.css ~/Desktop/CoS/projects/groupon-competency/static/
cp ~/competency-framework/static/admin-styles.css ~/Desktop/CoS/projects/groupon-competency/static/

touch ~/Desktop/CoS/projects/groupon-competency/tests/__init__.py

# Create .gitignore to prevent committing db, venv, and pycache artifacts
cat > ~/Desktop/CoS/projects/groupon-competency/.gitignore << 'EOF'
*.db
venv/
__pycache__/
*.pyc
.env
EOF
```

- [ ] **Step 1b: Verify flask-cors is in requirements.txt — add if missing**

```bash
grep -i "flask-cors" ~/Desktop/CoS/projects/groupon-competency/requirements.txt \
  || echo "Flask-CORS==4.0.0" >> ~/Desktop/CoS/projects/groupon-competency/requirements.txt
```

- [ ] **Step 2: Create a minimal placeholder app.py so the project is importable**

Create `~/Desktop/CoS/projects/groupon-competency/app.py` with just:

```python
# Groupon Competency — Flask app
# Full implementation in later tasks
from flask import Flask
app = Flask(__name__)

if __name__ == '__main__':
    app.run(debug=True)
```

- [ ] **Step 3: Commit scaffold**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/
git commit -m "feat: scaffold groupon-competency project from competency-framework fork"
```

---

## Task 2: Create rubrics.json

**Files:**
- Create: `projects/groupon-competency/rubrics.json`

- [ ] **Step 1: Write rubrics.json**

Create `~/Desktop/CoS/projects/groupon-competency/rubrics.json`:

```json
{
  "competencies": [
    {
      "id": "domain_expertise",
      "label": "Domain Expertise",
      "description": "Depth of technical and functional knowledge relevant to the role"
    },
    {
      "id": "problem_solving",
      "label": "Problem Solving",
      "description": "Ability to diagnose issues, identify root causes, and implement effective solutions"
    },
    {
      "id": "delivery",
      "label": "Delivery",
      "description": "Reliability in completing work on time, to quality, with minimal rework"
    },
    {
      "id": "communication",
      "label": "Communication",
      "description": "Clarity, consistency, and appropriateness of communication across audiences"
    },
    {
      "id": "collaboration",
      "label": "Collaboration",
      "description": "Effectiveness working across teams, sharing knowledge, and enabling others"
    },
    {
      "id": "leadership",
      "label": "Leadership",
      "description": "Influencing outcomes, developing others, and driving direction beyond own scope"
    }
  ],
  "descriptors": [
    {"score": 1, "label": "Emerging", "description": "Needs guidance; developing foundational understanding"},
    {"score": 2, "label": "Developing", "description": "Applies basics independently in familiar situations"},
    {"score": 3, "label": "Proficient", "description": "Consistently meets expectations; reliable performer"},
    {"score": 4, "label": "Advanced", "description": "Exceeds expectations; handles complexity and ambiguity"},
    {"score": 5, "label": "Expert", "description": "Sets the standard; multiplies impact across the team"}
  ],
  "role_levels": [
    {"id": "specialist", "label": "IT Specialist (L1)"},
    {"id": "engineer", "label": "IT Engineer (L2)"},
    {"id": "manager", "label": "IT Manager"},
    {"id": "director", "label": "IT Director"}
  ],
  "weights": {
    "specialist": {
      "domain_expertise": 0.30,
      "problem_solving": 0.25,
      "delivery": 0.20,
      "communication": 0.10,
      "collaboration": 0.10,
      "leadership": 0.05
    },
    "engineer": {
      "domain_expertise": 0.30,
      "problem_solving": 0.25,
      "delivery": 0.20,
      "communication": 0.10,
      "collaboration": 0.10,
      "leadership": 0.05
    },
    "manager": {
      "domain_expertise": 0.20,
      "problem_solving": 0.15,
      "delivery": 0.15,
      "communication": 0.20,
      "collaboration": 0.15,
      "leadership": 0.15
    },
    "director": {
      "domain_expertise": 0.10,
      "problem_solving": 0.10,
      "delivery": 0.10,
      "communication": 0.25,
      "collaboration": 0.15,
      "leadership": 0.30
    }
  },
  "score_bands": [
    {"min": 1.0, "max": 1.9, "label": "Below level", "description": "Development plan needed"},
    {"min": 2.0, "max": 2.9, "label": "Approaching level", "description": "Progressing with gaps"},
    {"min": 3.0, "max": 3.9, "label": "At level", "description": "Meeting expectations"},
    {"min": 4.0, "max": 4.9, "label": "Above level", "description": "Ready for next level consideration"},
    {"min": 5.0, "max": 5.0, "label": "Exceptional", "description": "Significantly exceeds level"}
  ]
}
```

- [ ] **Step 2: Verify weights sum to 1.0 for each role**

```python
import json
with open('rubrics.json') as f:
    r = json.load(f)
for role, weights in r['weights'].items():
    total = sum(weights.values())
    assert abs(total - 1.0) < 0.001, f"{role} weights sum to {total}"
    print(f"{role}: {total}")
```

Expected output: each role prints `1.0`.

- [ ] **Step 3: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/rubrics.json
git commit -m "feat: add rubrics.json with competency matrix and weights"
```

---

## Task 3: scoring.py — core logic (TDD)

**Files:**
- Create: `projects/groupon-competency/scoring.py`
- Create: `projects/groupon-competency/tests/test_scoring.py`

- [ ] **Step 1: Write failing tests**

Create `~/Desktop/CoS/projects/groupon-competency/tests/test_scoring.py`:

```python
import pytest
import json
import sys
import os
sys.path.insert(0, os.path.dirname(os.path.dirname(__file__)))

from scoring import compute_weighted_total, get_level_recommendation, generate_narrative

with open(os.path.join(os.path.dirname(os.path.dirname(__file__)), 'rubrics.json')) as f:
    RUBRICS = json.load(f)


class TestRubricIntegrity:
    def test_weights_sum_to_one_for_all_roles(self):
        for role, weights in RUBRICS['weights'].items():
            total = sum(weights.values())
            assert abs(total - 1.0) < 0.001, f"{role} weights sum to {total}"


class TestComputeWeightedTotal:
    def test_all_fives_returns_five(self):
        scores = {c['id']: {'score': 5} for c in RUBRICS['competencies']}
        result = compute_weighted_total(scores, 'specialist', RUBRICS)
        assert result == 5.0

    def test_all_ones_returns_one(self):
        scores = {c['id']: {'score': 1} for c in RUBRICS['competencies']}
        result = compute_weighted_total(scores, 'specialist', RUBRICS)
        assert result == 1.0

    def test_weights_applied_correctly_for_director(self):
        # director: leadership=0.30, rest lower — all 1 except leadership=5
        scores = {c['id']: {'score': 1} for c in RUBRICS['competencies']}
        scores['leadership'] = {'score': 5}
        result = compute_weighted_total(scores, 'director', RUBRICS)
        # leadership contributes 5*0.30=1.5, others contribute 1*(0.10+0.10+0.10+0.25+0.15)=0.70
        expected = round(1.5 + 0.70, 10)
        assert abs(result - expected) < 0.001

    def test_role_level_changes_result(self):
        scores = {c['id']: {'score': 3} for c in RUBRICS['competencies']}
        scores['leadership'] = {'score': 5}
        specialist = compute_weighted_total(scores, 'specialist', RUBRICS)
        director = compute_weighted_total(scores, 'director', RUBRICS)
        assert director > specialist  # leadership weighted more for director


class TestGetLevelRecommendation:
    def test_band_1(self):
        r = get_level_recommendation(1.5, RUBRICS)
        assert r['label'] == 'Below level'

    def test_band_2(self):
        r = get_level_recommendation(2.5, RUBRICS)
        assert r['label'] == 'Approaching level'

    def test_band_3(self):
        r = get_level_recommendation(3.5, RUBRICS)
        assert r['label'] == 'At level'

    def test_band_4(self):
        r = get_level_recommendation(4.5, RUBRICS)
        assert r['label'] == 'Above level'

    def test_band_5(self):
        r = get_level_recommendation(5.0, RUBRICS)
        assert r['label'] == 'Exceptional'

    def test_boundary_2_0(self):
        r = get_level_recommendation(2.0, RUBRICS)
        assert r['label'] == 'Approaching level'

    def test_boundary_4_9(self):
        r = get_level_recommendation(4.9, RUBRICS)
        assert r['label'] == 'Above level'


class TestGenerateNarrative:
    def _scores(self, vals):
        """vals: dict of competency_id -> score"""
        return {k: {'score': v} for k, v in vals.items()}

    def test_well_aligned_when_no_gap_gte_2(self):
        self_scores = self._scores({'domain_expertise': 3, 'problem_solving': 3,
                                    'delivery': 3, 'communication': 3,
                                    'collaboration': 3, 'leadership': 3})
        mgr_scores = self._scores({'domain_expertise': 4, 'problem_solving': 3,
                                   'delivery': 3, 'communication': 3,
                                   'collaboration': 3, 'leadership': 3})
        result = generate_narrative(self_scores, mgr_scores, RUBRICS)
        assert 'well-aligned' in result

    def test_employee_self_rates_higher(self):
        self_scores = self._scores({'domain_expertise': 5, 'problem_solving': 3,
                                    'delivery': 3, 'communication': 3,
                                    'collaboration': 3, 'leadership': 3})
        mgr_scores = self._scores({'domain_expertise': 2, 'problem_solving': 3,
                                   'delivery': 3, 'communication': 3,
                                   'collaboration': 3, 'leadership': 3})
        result = generate_narrative(self_scores, mgr_scores, RUBRICS)
        assert 'Domain Expertise' in result
        assert 'rates themselves higher' in result
        assert 'Manager rates' not in result  # only employee-higher direction triggered

    def test_manager_rates_higher(self):
        self_scores = self._scores({'domain_expertise': 2, 'problem_solving': 3,
                                    'delivery': 3, 'communication': 3,
                                    'collaboration': 3, 'leadership': 3})
        mgr_scores = self._scores({'domain_expertise': 5, 'problem_solving': 3,
                                   'delivery': 3, 'communication': 3,
                                   'collaboration': 3, 'leadership': 3})
        result = generate_narrative(self_scores, mgr_scores, RUBRICS)
        assert 'Domain Expertise' in result
        assert 'Manager rates' in result
        assert 'rates themselves higher' not in result  # only manager-higher direction triggered

    def test_gaps_in_both_directions(self):
        self_scores = self._scores({'domain_expertise': 5, 'problem_solving': 3,
                                    'delivery': 3, 'communication': 3,
                                    'collaboration': 3, 'leadership': 1})
        mgr_scores = self._scores({'domain_expertise': 2, 'problem_solving': 3,
                                   'delivery': 3, 'communication': 3,
                                   'collaboration': 3, 'leadership': 4})
        result = generate_narrative(self_scores, mgr_scores, RUBRICS)
        assert 'rates themselves higher' in result
        assert 'Manager rates' in result

    def test_rule_1_takes_precedence_over_directional_gaps(self):
        # All gaps < 2, even if employee self-rates higher on some
        self_scores = self._scores({'domain_expertise': 4, 'problem_solving': 3,
                                    'delivery': 3, 'communication': 3,
                                    'collaboration': 3, 'leadership': 3})
        mgr_scores = self._scores({'domain_expertise': 3, 'problem_solving': 3,
                                   'delivery': 3, 'communication': 3,
                                   'collaboration': 3, 'leadership': 3})
        result = generate_narrative(self_scores, mgr_scores, RUBRICS)
        assert 'well-aligned' in result
```

- [ ] **Step 2: Run tests — confirm they fail because scoring.py does not exist yet**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/test_scoring.py -v 2>&1 | head -30
```

Expected: `ModuleNotFoundError: No module named 'scoring'`

- [ ] **Step 3: Create scoring.py with implementations**

Create `~/Desktop/CoS/projects/groupon-competency/scoring.py`:

```python
"""
Core scoring logic for the Groupon Competency tool.
All functions are pure (no Flask, no DB) for easy testing.
"""
from typing import Dict, Any


def compute_weighted_total(scores: Dict[str, Dict], role_level: str, rubrics: Dict) -> float:
    """
    Compute weighted average score for an assessment.

    Args:
        scores: {competency_id: {'score': int, 'descriptor': str}}
        role_level: one of 'specialist', 'engineer', 'manager', 'director'
        rubrics: loaded rubrics.json dict

    Returns:
        float weighted total, rounded to 2 decimal places
    """
    weights = rubrics['weights'][role_level]
    total = sum(scores[cid]['score'] * weight for cid, weight in weights.items())
    return round(total, 2)


def get_level_recommendation(weighted_total: float, rubrics: Dict) -> Dict[str, str]:
    """
    Map a weighted total to a score band recommendation.

    Returns dict with 'label' and 'description' keys.
    """
    for band in rubrics['score_bands']:
        if band['min'] <= weighted_total <= band['max']:
            return {'label': band['label'], 'description': band['description']}
    # Fallback — should not happen if score is 1.0-5.0
    return {'label': 'Unknown', 'description': ''}


def generate_narrative(self_scores: Dict, manager_scores: Dict, rubrics: Dict) -> str:
    """
    Generate a rule-based narrative summary of the gap between self and manager scores.

    Rules evaluated in order; first match wins:
      1. No gaps >= 2 (any direction) -> well-aligned message
      2. Employee self-rates higher (>=2) on some, manager does not -> employee-higher message
      3. Manager rates higher (>=2) on some, employee does not -> manager-higher message
      4. Gaps >= 2 in both directions -> combined message
    """
    competency_labels = {c['id']: c['label'] for c in rubrics['competencies']}

    employee_higher = []  # competencies where self_score - mgr_score >= 2
    manager_higher = []   # competencies where mgr_score - self_score >= 2

    for cid in competency_labels:
        self_score = self_scores[cid]['score']
        mgr_score = manager_scores[cid]['score']
        gap = self_score - mgr_score
        if gap >= 2:
            employee_higher.append(competency_labels[cid])
        elif gap <= -2:
            manager_higher.append(competency_labels[cid])

    # Rule 1: no gaps >= 2 in either direction
    if not employee_higher and not manager_higher:
        return "Self and manager ratings are well-aligned across all competencies."

    parts = []

    # Rule 2 / Rule 4 (employee side)
    if employee_higher:
        listed = ', '.join(employee_higher)
        parts.append(f"Employee rates themselves higher on {listed}.")

    # Rule 3 / Rule 4 (manager side)
    if manager_higher:
        listed = ', '.join(manager_higher)
        parts.append(f"Manager rates {listed} above the employee's self-assessment.")

    return ' '.join(parts)
```

- [ ] **Step 4: Run tests — confirm all pass**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/test_scoring.py -v
```

Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/scoring.py projects/groupon-competency/tests/test_scoring.py
git commit -m "feat: add scoring module with weighted total, level recommendation, and narrative logic"
```

---

## Task 4: app.py — Flask setup, DB, and auth

**Files:**
- Modify: `projects/groupon-competency/app.py` (replace placeholder)

This task rewrites `app.py` through the auth routes only. Assessment routes come in Task 5.

- [ ] **Step 1: Replace app.py with the full Flask setup (no assessment routes yet)**

Overwrite `~/Desktop/CoS/projects/groupon-competency/app.py`:

```python
#!/usr/bin/env python3
"""Groupon Competency — job leveling tool for Groupon IT roles."""

import os
import json
import hashlib
import secrets
import sqlite3
import bcrypt
from datetime import datetime, timedelta
from functools import wraps
from collections import defaultdict

from flask import Flask, request, jsonify, render_template, session, send_file
from flask_cors import CORS

from scoring import compute_weighted_total, get_level_recommendation, generate_narrative

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', secrets.token_hex(32))
CORS(app)

ADMIN_PASSWORD_HASH = os.environ.get(
    'ADMIN_PASSWORD_HASH',
    bcrypt.hashpw(b'admin123', bcrypt.gensalt()).decode('utf-8')
)
DB_PATH = os.environ.get('DB_PATH', 'competency.db')
RATE_LIMIT_ATTEMPTS = 5
RATE_LIMIT_WINDOW = 900  # 15 minutes

failed_attempts = defaultdict(list)

RUBRICS_PATH = os.path.join(os.path.dirname(__file__), 'rubrics.json')
with open(RUBRICS_PATH) as f:
    RUBRICS = json.load(f)


# --- DB ---

def init_db():
    conn = sqlite3.connect(DB_PATH)
    c = conn.cursor()
    c.execute('''
        CREATE TABLE IF NOT EXISTS assessments (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            employee_name TEXT NOT NULL,
            role_level TEXT NOT NULL,
            assessor_type TEXT NOT NULL,
            assessor_name TEXT NOT NULL,
            self_assessment_id INTEGER,
            scores TEXT NOT NULL,
            weighted_total REAL NOT NULL,
            submitted_at TEXT NOT NULL,
            FOREIGN KEY (self_assessment_id) REFERENCES assessments(id),
            UNIQUE (self_assessment_id)
        )
    ''')
    conn.commit()
    conn.close()


def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn


# --- Auth helpers ---

def hash_ip(ip: str) -> str:
    return hashlib.sha256((ip + 'salt').encode()).hexdigest()[:16]


def check_rate_limit(ip: str) -> bool:
    now = datetime.now()
    h = hash_ip(ip)
    failed_attempts[h] = [
        a for a in failed_attempts[h]
        if now - a < timedelta(seconds=RATE_LIMIT_WINDOW)
    ]
    return len(failed_attempts[h]) >= RATE_LIMIT_ATTEMPTS


def record_failed_attempt(ip: str):
    failed_attempts[hash_ip(ip)].append(datetime.now())


def admin_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if not session.get('admin_authenticated'):
            return jsonify({'error': 'Admin authentication required'}), 401
        return f(*args, **kwargs)
    return decorated


# --- Pages ---

@app.route('/')
def index():
    return render_template('participant.html')


@app.route('/admin')
def admin():
    return render_template('admin.html')


# --- Auth routes ---

@app.route('/api/auth/login', methods=['POST'])
def admin_login():
    data = request.get_json()
    password = data.get('password', '')
    if check_rate_limit(request.remote_addr):
        return jsonify({'error': 'Too many failed attempts. Try again later.'}), 429
    if bcrypt.checkpw(password.encode(), ADMIN_PASSWORD_HASH.encode()):
        session['admin_authenticated'] = True
        session.permanent = True
        return jsonify({'success': True})
    record_failed_attempt(request.remote_addr)
    return jsonify({'error': 'Invalid password'}), 401


@app.route('/api/auth/logout', methods=['POST'])
@admin_required
def admin_logout():
    session.pop('admin_authenticated', None)
    return jsonify({'success': True})


@app.route('/api/auth/check')
def check_auth():
    if session.get('admin_authenticated'):
        return jsonify({'authenticated': True})
    return jsonify({'authenticated': False}), 401


# --- Rubrics ---

@app.route('/api/rubrics')
def get_rubrics():
    return jsonify(RUBRICS)


if __name__ == '__main__':
    init_db()
    app.run(debug=True, port=5001)
```

- [ ] **Step 2: Smoke-test the app starts**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -c "from app import app, init_db; init_db(); print('OK')"
```

Expected: prints `OK` with no errors.

- [ ] **Step 3: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/app.py
git commit -m "feat: add Flask setup, DB schema, auth routes, and rubrics endpoint"
```

---

## Task 5: Assessment submission and listing routes

**Files:**
- Modify: `projects/groupon-competency/app.py`
- Create: `projects/groupon-competency/tests/test_api.py`

- [ ] **Step 1: Write failing API tests**

Create `~/Desktop/CoS/projects/groupon-competency/tests/test_api.py`:

```python
import pytest
import json
import sys
import os
sys.path.insert(0, os.path.dirname(os.path.dirname(__file__)))

import app as app_module
from app import app, init_db

@pytest.fixture
def client(tmp_path):
    """Each test gets its own SQLite file so connections share the same DB."""
    db_file = str(tmp_path / 'test.db')
    app_module.DB_PATH = db_file
    app_module.failed_attempts.clear()  # reset rate-limit state between tests
    app.config['TESTING'] = True
    app.config['SECRET_KEY'] = 'test-secret'
    with app.test_client() as client:
        init_db()
        yield client


def _self_assessment_payload():
    return {
        'assessor_type': 'self',
        'employee_name': 'Alice Smith',
        'assessor_name': 'Alice Smith',
        'role_level': 'engineer',
        'scores': {
            'domain_expertise': {'score': 4, 'descriptor': 'Advanced'},
            'problem_solving': {'score': 3, 'descriptor': 'Proficient'},
            'delivery': {'score': 4, 'descriptor': 'Advanced'},
            'communication': {'score': 3, 'descriptor': 'Proficient'},
            'collaboration': {'score': 3, 'descriptor': 'Proficient'},
            'leadership': {'score': 2, 'descriptor': 'Developing'}
        }
    }


class TestSubmitSelfAssessment:
    def test_returns_201_with_id(self, client):
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        assert rv.status_code == 201
        data = rv.get_json()
        assert 'id' in data
        assert 'weighted_total' in data

    def test_weighted_total_is_correct(self, client):
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        data = rv.get_json()
        # engineer weights: domain=0.30*4 + ps=0.25*3 + delivery=0.20*4 +
        #                   comm=0.10*3 + collab=0.10*3 + leadership=0.05*2
        expected = round(0.30*4 + 0.25*3 + 0.20*4 + 0.10*3 + 0.10*3 + 0.05*2, 2)
        assert round(data['weighted_total'], 2) == expected

    def test_missing_scores_returns_400(self, client):
        payload = _self_assessment_payload()
        del payload['scores']
        rv = client.post('/api/assessments', json=payload)
        assert rv.status_code == 400

    def test_invalid_role_level_returns_400(self, client):
        payload = _self_assessment_payload()
        payload['role_level'] = 'janitor'
        rv = client.post('/api/assessments', json=payload)
        assert rv.status_code == 400


class TestSubmitManagerAssessment:
    def _submit_self(self, client):
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        return rv.get_json()['id']

    def _manager_payload(self, self_id):
        payload = _self_assessment_payload()
        payload['assessor_type'] = 'manager'
        payload['assessor_name'] = 'Bob Manager'
        payload['self_assessment_id'] = self_id
        return payload

    def test_manager_assessment_links_to_self(self, client):
        self_id = self._submit_self(client)
        rv = client.post('/api/assessments', json=self._manager_payload(self_id))
        assert rv.status_code == 201

    def test_duplicate_manager_assessment_returns_409(self, client):
        self_id = self._submit_self(client)
        client.post('/api/assessments', json=self._manager_payload(self_id))
        rv = client.post('/api/assessments', json=self._manager_payload(self_id))
        assert rv.status_code == 409

    def test_manager_without_self_assessment_id_returns_400(self, client):
        payload = _self_assessment_payload()
        payload['assessor_type'] = 'manager'
        payload['assessor_name'] = 'Bob Manager'
        rv = client.post('/api/assessments', json=payload)
        assert rv.status_code == 400


class TestListSelfAssessments:
    def test_returns_list_of_self_assessments(self, client):
        client.post('/api/assessments', json=_self_assessment_payload())
        rv = client.get('/api/self-assessments')
        assert rv.status_code == 200
        data = rv.get_json()
        assert len(data) == 1
        assert data[0]['employee_name'] == 'Alice Smith'


class TestAdminListAssessments:
    def _login(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})

    def test_requires_auth(self, client):
        rv = client.get('/api/assessments')
        assert rv.status_code == 401

    def test_returns_all_assessments_when_authed(self, client):
        self._login(client)
        client.post('/api/assessments', json=_self_assessment_payload())
        rv = client.get('/api/assessments')
        assert rv.status_code == 200
        assert len(rv.get_json()) == 1


class TestDeleteAssessment:
    def _login(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})

    def test_delete_requires_auth(self, client):
        client.post('/api/assessments', json=_self_assessment_payload())
        rv = client.delete('/api/assessments/1')
        assert rv.status_code == 401

    def test_delete_removes_assessment(self, client):
        self._login(client)
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        aid = rv.get_json()['id']
        client.delete(f'/api/assessments/{aid}')
        rv = client.get('/api/assessments')
        assert len(rv.get_json()) == 0

    def test_delete_unblocks_manager_resubmission(self, client):
        """Deleting a manager assessment allows a new one to be submitted."""
        self._login(client)
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        self_id = rv.get_json()['id']
        mgr_payload = _self_assessment_payload()
        mgr_payload.update({'assessor_type': 'manager', 'assessor_name': 'Bob',
                            'self_assessment_id': self_id})
        rv = client.post('/api/assessments', json=mgr_payload)
        mgr_id = rv.get_json()['id']
        # Second submission blocked
        assert client.post('/api/assessments', json=mgr_payload).status_code == 409
        # Admin deletes the manager assessment
        client.delete(f'/api/assessments/{mgr_id}')
        # Now resubmission succeeds
        assert client.post('/api/assessments', json=mgr_payload).status_code == 201


class TestAuth:
    def test_login_success(self, client):
        rv = client.post('/api/auth/login', json={'password': 'admin123'})
        assert rv.status_code == 200
        assert rv.get_json()['success'] is True

    def test_login_wrong_password(self, client):
        rv = client.post('/api/auth/login', json={'password': 'wrong'})
        assert rv.status_code == 401

    def test_auth_check_when_authenticated(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})
        rv = client.get('/api/auth/check')
        assert rv.status_code == 200
        assert rv.get_json()['authenticated'] is True

    def test_auth_check_when_not_authenticated(self, client):
        rv = client.get('/api/auth/check')
        assert rv.status_code == 401

    def test_logout_clears_session(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})
        client.post('/api/auth/logout')
        rv = client.get('/api/auth/check')
        assert rv.status_code == 401

    def test_rate_limit_after_five_failures(self, client):
        import app as app_module
        app_module.RATE_LIMIT_ATTEMPTS = 3  # lower for test speed
        for _ in range(3):
            client.post('/api/auth/login', json={'password': 'wrong'})
        rv = client.post('/api/auth/login', json={'password': 'wrong'})
        assert rv.status_code == 429
        app_module.RATE_LIMIT_ATTEMPTS = 5  # restore


class TestRubrics:
    def test_rubrics_endpoint_returns_competency_ids(self, client):
        rv = client.get('/api/rubrics')
        assert rv.status_code == 200
        data = rv.get_json()
        ids = {c['id'] for c in data['competencies']}
        assert ids == {'domain_expertise', 'problem_solving', 'delivery',
                       'communication', 'collaboration', 'leadership'}


class TestExports:
    def _login(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})

    def _submit_self(self, client):
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        return rv.get_json()['id']

    def test_csv_export_requires_auth(self, client):
        rv = client.get('/api/export/csv')
        assert rv.status_code == 401

    def test_csv_export_returns_csv_content_type(self, client):
        self._login(client)
        self._submit_self(client)
        rv = client.get('/api/export/csv')
        assert rv.status_code == 200
        assert 'text/csv' in rv.content_type

    def test_csv_contains_expected_columns(self, client):
        self._login(client)
        self._submit_self(client)
        rv = client.get('/api/export/csv')
        header = rv.data.decode().split('\n')[0]
        assert 'employee_name' in header
        assert 'weighted_total' in header
        assert 'domain_expertise_score' in header

    def test_pdf_export_requires_auth(self, client):
        self_id = self._submit_self(client)
        rv = client.get(f'/api/export/pdf/{self_id}')
        assert rv.status_code == 401

    def test_pdf_export_returns_pdf_content_type(self, client):
        self._login(client)
        self_id = self._submit_self(client)
        rv = client.get(f'/api/export/pdf/{self_id}')
        assert rv.status_code == 200
        assert rv.content_type == 'application/pdf'
```

- [ ] **Step 2: Run tests — confirm they fail (routes not defined)**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/test_api.py -v 2>&1 | head -30
```

Expected: failures due to 404s on undefined routes.

- [ ] **Step 3: Add assessment routes to app.py**

Add the following routes to `app.py` (before `if __name__ == '__main__':`):

```python
VALID_ROLE_LEVELS = {rl['id'] for rl in RUBRICS['role_levels']}
VALID_COMPETENCY_IDS = {c['id'] for c in RUBRICS['competencies']}


@app.route('/api/assessments', methods=['POST'])
def submit_assessment():
    data = request.get_json()

    employee_name = data.get('employee_name', '').strip()
    assessor_name = data.get('assessor_name', '').strip()
    role_level = data.get('role_level', '').strip()
    assessor_type = data.get('assessor_type', '').strip()
    scores = data.get('scores')
    self_assessment_id = data.get('self_assessment_id')

    # Validate required fields
    if not all([employee_name, assessor_name, role_level, assessor_type, scores]):
        return jsonify({'error': 'Missing required fields'}), 400
    if role_level not in VALID_ROLE_LEVELS:
        return jsonify({'error': f'Invalid role_level: {role_level}'}), 400
    if assessor_type not in ('self', 'manager'):
        return jsonify({'error': 'assessor_type must be self or manager'}), 400
    if set(scores.keys()) != VALID_COMPETENCY_IDS:
        return jsonify({'error': 'scores must include all competencies'}), 400
    if assessor_type == 'manager' and self_assessment_id is None:
        return jsonify({'error': 'self_assessment_id required for manager assessments'}), 400

    weighted_total = compute_weighted_total(scores, role_level, RUBRICS)

    conn = get_db()
    c = conn.cursor()
    try:
        c.execute('''
            INSERT INTO assessments
                (employee_name, role_level, assessor_type, assessor_name,
                 self_assessment_id, scores, weighted_total, submitted_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        ''', (
            employee_name, role_level, assessor_type, assessor_name,
            self_assessment_id, json.dumps(scores),
            weighted_total, datetime.now().isoformat()
        ))
        conn.commit()
        new_id = c.lastrowid
    except sqlite3.IntegrityError:
        conn.close()
        return jsonify({
            'error': 'A manager assessment already exists for this employee. '
                     'Contact an admin to remove it before resubmitting.'
        }), 409
    conn.close()

    return jsonify({'id': new_id, 'weighted_total': weighted_total}), 201


@app.route('/api/self-assessments')
def list_self_assessments():
    """Public endpoint — returns all self-assessments for manager dropdown."""
    conn = get_db()
    rows = conn.execute(
        "SELECT id, employee_name, role_level FROM assessments WHERE assessor_type = 'self' ORDER BY employee_name"
    ).fetchall()
    conn.close()
    return jsonify([dict(r) for r in rows])


@app.route('/api/assessments')
@admin_required
def list_assessments():
    conn = get_db()
    rows = conn.execute(
        'SELECT * FROM assessments ORDER BY submitted_at DESC'
    ).fetchall()
    conn.close()
    return jsonify([dict(r) for r in rows])


@app.route('/api/assessments/<int:assessment_id>', methods=['DELETE'])
@admin_required
def delete_assessment(assessment_id):
    conn = get_db()
    conn.execute('DELETE FROM assessments WHERE id = ?', (assessment_id,))
    conn.commit()
    conn.close()
    return jsonify({'success': True})
```

- [ ] **Step 4: Run tests — confirm all pass**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/test_api.py -v
```

Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/app.py projects/groupon-competency/tests/test_api.py
git commit -m "feat: add assessment submission, listing, and delete routes with tests"
```

---

## Task 6: Gap analysis route

**Files:**
- Modify: `projects/groupon-competency/app.py`
- Modify: `projects/groupon-competency/tests/test_api.py`

- [ ] **Step 1: Write failing test for gap analysis**

Add the following class to `tests/test_api.py`:

```python
class TestGapAnalysis:
    def _setup(self, client):
        """Submit self + manager assessments and return self_id."""
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        self_id = rv.get_json()['id']
        mgr_payload = _self_assessment_payload()
        mgr_payload['assessor_type'] = 'manager'
        mgr_payload['assessor_name'] = 'Bob Manager'
        mgr_payload['self_assessment_id'] = self_id
        # Give manager different scores to create gaps
        mgr_payload['scores']['domain_expertise'] = {'score': 2, 'descriptor': 'Developing'}
        client.post('/api/assessments', json=mgr_payload)
        return self_id

    def test_requires_auth(self, client):
        self_id = self._setup(client)
        rv = client.get(f'/api/gap-analysis/{self_id}')
        assert rv.status_code == 401

    def test_returns_gap_data(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})
        self_id = self._setup(client)
        rv = client.get(f'/api/gap-analysis/{self_id}')
        assert rv.status_code == 200
        data = rv.get_json()
        assert 'self_assessment' in data
        assert 'manager_assessment' in data
        assert 'gaps' in data
        assert 'narrative' in data

    def test_gap_flagged_for_large_difference(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})
        self_id = self._setup(client)
        rv = client.get(f'/api/gap-analysis/{self_id}')
        gaps = rv.get_json()['gaps']
        domain_gap = next(g for g in gaps if g['competency_id'] == 'domain_expertise')
        assert domain_gap['flagged'] is True  # self=4 vs mgr=2 -> gap=2

    def test_returns_404_when_no_manager_assessment(self, client):
        client.post('/api/auth/login', json={'password': 'admin123'})
        rv = client.post('/api/assessments', json=_self_assessment_payload())
        self_id = rv.get_json()['id']
        rv = client.get(f'/api/gap-analysis/{self_id}')
        assert rv.status_code == 404
```

- [ ] **Step 2: Run new test — confirm it fails**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/test_api.py::TestGapAnalysis -v 2>&1 | head -20
```

Expected: 404 failures (route not defined).

- [ ] **Step 3: Add gap analysis route to app.py**

Add before `if __name__ == '__main__':`:

```python
@app.route('/api/gap-analysis/<int:self_assessment_id>')
@admin_required
def gap_analysis(self_assessment_id):
    conn = get_db()
    self_row = conn.execute(
        "SELECT * FROM assessments WHERE id = ? AND assessor_type = 'self'",
        (self_assessment_id,)
    ).fetchone()
    if not self_row:
        conn.close()
        return jsonify({'error': 'Self-assessment not found'}), 404

    mgr_row = conn.execute(
        "SELECT * FROM assessments WHERE self_assessment_id = ? AND assessor_type = 'manager'",
        (self_assessment_id,)
    ).fetchone()
    conn.close()

    if not mgr_row:
        return jsonify({'error': 'No manager assessment found for this employee'}), 404

    self_scores = json.loads(self_row['scores'])
    mgr_scores = json.loads(mgr_row['scores'])
    role_level = self_row['role_level']

    self_rec = get_level_recommendation(self_row['weighted_total'], RUBRICS)
    mgr_rec = get_level_recommendation(mgr_row['weighted_total'], RUBRICS)
    narrative = generate_narrative(self_scores, mgr_scores, RUBRICS)

    gaps = []
    for comp in RUBRICS['competencies']:
        cid = comp['id']
        self_score = self_scores[cid]['score']
        mgr_score = mgr_scores[cid]['score']
        diff = mgr_score - self_score
        gaps.append({
            'competency_id': cid,
            'competency_label': comp['label'],
            'self_score': self_score,
            'manager_score': mgr_score,
            'difference': diff,
            'flagged': abs(diff) >= 2
        })

    return jsonify({
        'self_assessment': {
            'id': self_row['id'],
            'employee_name': self_row['employee_name'],
            'role_level': role_level,
            'weighted_total': self_row['weighted_total'],
            'recommendation': self_rec,
            'scores': self_scores
        },
        'manager_assessment': {
            'id': mgr_row['id'],
            'assessor_name': mgr_row['assessor_name'],
            'weighted_total': mgr_row['weighted_total'],
            'recommendation': mgr_rec,
            'scores': mgr_scores
        },
        'gaps': gaps,
        'narrative': narrative
    })
```

- [ ] **Step 4: Run all tests — confirm everything passes**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/ -v
```

Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/app.py projects/groupon-competency/tests/test_api.py
git commit -m "feat: add gap analysis route with per-competency diff, flagging, and narrative"
```

---

## Task 7: Export routes (PDF and CSV)

**Files:**
- Modify: `projects/groupon-competency/app.py`

No automated tests for PDF/CSV binary output — these are validated manually in the next step.

- [ ] **Step 1: Add import for ReportLab and pandas at top of app.py**

Add to the imports block in `app.py`:

```python
import io
import pandas as pd
from reportlab.lib.pagesizes import A4
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.units import inch
from reportlab.lib import colors
```

- [ ] **Step 2: Add PDF export route to app.py**

Add before `if __name__ == '__main__':`:

```python
@app.route('/api/export/pdf/<int:self_assessment_id>')
@admin_required
def export_pdf(self_assessment_id):
    conn = get_db()
    self_row = conn.execute(
        "SELECT * FROM assessments WHERE id = ? AND assessor_type = 'self'",
        (self_assessment_id,)
    ).fetchone()
    if not self_row:
        conn.close()
        return jsonify({'error': 'Self-assessment not found'}), 404

    mgr_row = conn.execute(
        "SELECT * FROM assessments WHERE self_assessment_id = ? AND assessor_type = 'manager'",
        (self_assessment_id,)
    ).fetchone()
    conn.close()

    self_scores = json.loads(self_row['scores'])
    mgr_scores = json.loads(mgr_row['scores']) if mgr_row else None

    buf = io.BytesIO()
    doc = SimpleDocTemplate(buf, pagesize=A4, rightMargin=inch, leftMargin=inch,
                            topMargin=inch, bottomMargin=inch)
    styles = getSampleStyleSheet()
    story = []

    role_label = next(
        rl['label'] for rl in RUBRICS['role_levels']
        if rl['id'] == self_row['role_level']
    )

    story.append(Paragraph(f"Competency Assessment Report", styles['Title']))
    story.append(Paragraph(f"Employee: {self_row['employee_name']}", styles['Normal']))
    story.append(Paragraph(f"Role: {role_label}", styles['Normal']))
    story.append(Paragraph(f"Date: {self_row['submitted_at'][:10]}", styles['Normal']))
    story.append(Spacer(1, 0.2 * inch))

    # Self assessment section
    self_rec = get_level_recommendation(self_row['weighted_total'], RUBRICS)
    story.append(Paragraph("Self Assessment", styles['Heading2']))
    story.append(Paragraph(
        f"Weighted Score: {self_row['weighted_total']:.2f} — {self_rec['label']}: {self_rec['description']}",
        styles['Normal']
    ))
    story.append(Spacer(1, 0.1 * inch))

    # Competency table
    header = ['Competency', 'Self Score', 'Descriptor']
    if mgr_scores:
        header += ['Manager Score', 'Gap']
    table_data = [header]
    for comp in RUBRICS['competencies']:
        cid = comp['id']
        s = self_scores[cid]
        row = [comp['label'], str(s['score']), s.get('descriptor', '')]
        if mgr_scores:
            m = mgr_scores[cid]
            gap = m['score'] - s['score']
            row += [str(m['score']), f"{gap:+d}"]
        table_data.append(row)

    t = Table(table_data, repeatRows=1)
    t.setStyle(TableStyle([
        ('BACKGROUND', (0, 0), (-1, 0), colors.HexColor('#1a73e8')),
        ('TEXTCOLOR', (0, 0), (-1, 0), colors.white),
        ('FONTNAME', (0, 0), (-1, 0), 'Helvetica-Bold'),
        ('FONTSIZE', (0, 0), (-1, -1), 9),
        ('ROWBACKGROUNDS', (0, 1), (-1, -1), [colors.white, colors.HexColor('#f5f5f5')]),
        ('GRID', (0, 0), (-1, -1), 0.5, colors.grey),
    ]))
    story.append(t)

    if mgr_scores:
        story.append(Spacer(1, 0.2 * inch))
        mgr_rec = get_level_recommendation(mgr_row['weighted_total'], RUBRICS)
        story.append(Paragraph("Manager Assessment", styles['Heading2']))
        story.append(Paragraph(
            f"Weighted Score: {mgr_row['weighted_total']:.2f} — {mgr_rec['label']}: {mgr_rec['description']}",
            styles['Normal']
        ))
        story.append(Spacer(1, 0.1 * inch))
        narrative = generate_narrative(self_scores, mgr_scores, RUBRICS)
        story.append(Paragraph(f"Summary: {narrative}", styles['Normal']))

    doc.build(story)
    buf.seek(0)
    filename = f"competency_{self_row['employee_name'].replace(' ', '_')}_{self_row['submitted_at'][:10]}.pdf"
    return send_file(buf, mimetype='application/pdf',
                     as_attachment=True, download_name=filename)


@app.route('/api/export/csv')
@admin_required
def export_csv():
    conn = get_db()
    rows = conn.execute('SELECT * FROM assessments ORDER BY submitted_at DESC').fetchall()
    conn.close()

    records = []
    for row in rows:
        scores = json.loads(row['scores'])
        rec = {
            'id': row['id'],
            'employee_name': row['employee_name'],
            'role_level': row['role_level'],
            'assessor_type': row['assessor_type'],
            'assessor_name': row['assessor_name'],
            'weighted_total': row['weighted_total'],
            'submitted_at': row['submitted_at'],
        }
        for comp in RUBRICS['competencies']:
            cid = comp['id']
            rec[f"{cid}_score"] = scores.get(cid, {}).get('score', '')
            rec[f"{cid}_descriptor"] = scores.get(cid, {}).get('descriptor', '')
        records.append(rec)

    df = pd.DataFrame(records)
    buf = io.StringIO()
    df.to_csv(buf, index=False)
    buf.seek(0)
    return send_file(
        io.BytesIO(buf.getvalue().encode()),
        mimetype='text/csv',
        as_attachment=True,
        download_name='groupon_competency_assessments.csv'
    )
```

- [ ] **Step 2: Run existing tests to confirm nothing broke**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/ -v
```

Expected: all tests still pass.

- [ ] **Step 3: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/app.py
git commit -m "feat: add PDF and CSV export routes"
```

---

## Task 8: Participant frontend

**Files:**
- Modify: `projects/groupon-competency/templates/participant.html`
- Modify: `projects/groupon-competency/static/participant.js`

This task replaces the survey UI with the two-mode competency assessment form. The HTML and JS are rewritten from scratch — the forked files are used only as a reference for the layout skeleton.

- [ ] **Step 1: Rewrite participant.html**

Overwrite `~/Desktop/CoS/projects/groupon-competency/templates/participant.html` with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Groupon IT Competency Assessment</title>
  <link rel="stylesheet" href="/static/participant-styles.css">
  <style>
    .mode-selector { display: flex; gap: 1rem; margin-bottom: 2rem; }
    .mode-btn { flex: 1; padding: 1rem; border: 2px solid #ddd; border-radius: 8px;
                background: white; cursor: pointer; font-size: 1rem; }
    .mode-btn.active { border-color: #1a73e8; background: #e8f0fe; }
    .competency-card { border: 1px solid #ddd; border-radius: 8px; padding: 1.5rem;
                       margin-bottom: 1rem; background: white; }
    .competency-title { font-weight: bold; font-size: 1.1rem; margin-bottom: 0.5rem; }
    .competency-desc { color: #666; font-size: 0.9rem; margin-bottom: 1rem; }
    .score-options { display: flex; gap: 0.5rem; flex-wrap: wrap; }
    .score-option { border: 2px solid #ddd; border-radius: 6px; padding: 0.6rem 1rem;
                    cursor: pointer; font-size: 0.9rem; }
    .score-option.selected { border-color: #1a73e8; background: #e8f0fe; }
    .score-option .score-num { font-weight: bold; font-size: 1.1rem; }
    .score-option .score-label { font-size: 0.8rem; color: #555; }
    #success-screen { display: none; text-align: center; padding: 3rem; }
    .hidden { display: none !important; }
  </style>
</head>
<body>
  <div id="app" style="max-width: 700px; margin: 0 auto; padding: 2rem;">
    <h1>Groupon IT Competency Assessment</h1>

    <!-- Step 1: Mode selection -->
    <div id="step-mode">
      <p>Select your assessment mode:</p>
      <div class="mode-selector">
        <button class="mode-btn" id="btn-self" onclick="selectMode('self')">
          <strong>Self Assessment</strong><br>
          <small>Rate your own competencies</small>
        </button>
        <button class="mode-btn" id="btn-manager" onclick="selectMode('manager')">
          <strong>Manager Assessment</strong><br>
          <small>Rate a direct report</small>
        </button>
      </div>
    </div>

    <!-- Step 2: Identity form -->
    <div id="step-identity" class="hidden">
      <div id="self-identity">
        <label>Your name *<br>
          <input type="text" id="self-name" required style="width:100%;padding:0.5rem;margin-top:0.3rem;">
        </label><br><br>
        <label>Your role level *<br>
          <select id="self-role" style="width:100%;padding:0.5rem;margin-top:0.3rem;">
            <option value="">— Select —</option>
          </select>
        </label>
      </div>
      <div id="manager-identity" class="hidden">
        <label>Your name (manager) *<br>
          <input type="text" id="mgr-name" required style="width:100%;padding:0.5rem;margin-top:0.3rem;">
        </label><br><br>
        <label>Select employee to assess *<br>
          <select id="mgr-employee-select" style="width:100%;padding:0.5rem;margin-top:0.3rem;">
            <option value="">— Select employee —</option>
          </select>
        </label>
      </div>
      <br>
      <button onclick="goToRubric()">Next →</button>
    </div>

    <!-- Step 3: Rubric form -->
    <div id="step-rubric" class="hidden">
      <h2 id="rubric-heading"></h2>
      <div id="competency-cards"></div>
      <br>
      <button onclick="submitAssessment()">Submit Assessment</button>
      <div id="submit-error" style="color:red;margin-top:0.5rem;"></div>
    </div>

    <!-- Success -->
    <div id="success-screen">
      <h2>✓ Assessment Submitted</h2>
      <p>Thank you. Your assessment has been recorded.</p>
    </div>
  </div>

  <script src="/static/participant.js"></script>
</body>
</html>
```

- [ ] **Step 2: Rewrite participant.js**

Overwrite `~/Desktop/CoS/projects/groupon-competency/static/participant.js` with:

```javascript
let RUBRICS = null;
let currentMode = null;
let selectedSelfAssessmentId = null;
let selfAssessments = [];

async function loadRubrics() {
  const res = await fetch('/api/rubrics');
  RUBRICS = await res.json();
  populateRoleDropdown();
}

function populateRoleDropdown() {
  const sel = document.getElementById('self-role');
  RUBRICS.role_levels.forEach(rl => {
    const opt = document.createElement('option');
    opt.value = rl.id;
    opt.textContent = rl.label;
    sel.appendChild(opt);
  });
}

async function loadSelfAssessments() {
  const res = await fetch('/api/self-assessments');
  selfAssessments = await res.json();
  const sel = document.getElementById('mgr-employee-select');
  sel.innerHTML = '<option value="">— Select employee —</option>';
  selfAssessments.forEach(sa => {
    const opt = document.createElement('option');
    opt.value = sa.id;
    opt.textContent = `${sa.employee_name} (${sa.role_level})`;
    sel.appendChild(opt);
  });
}

function selectMode(mode) {
  currentMode = mode;
  document.getElementById('btn-self').classList.toggle('active', mode === 'self');
  document.getElementById('btn-manager').classList.toggle('active', mode === 'manager');
  document.getElementById('step-mode').classList.add('hidden');
  document.getElementById('step-identity').classList.remove('hidden');
  document.getElementById('self-identity').classList.toggle('hidden', mode !== 'self');
  document.getElementById('manager-identity').classList.toggle('hidden', mode !== 'manager');
  if (mode === 'manager') loadSelfAssessments();
}

function goToRubric() {
  if (currentMode === 'self') {
    const name = document.getElementById('self-name').value.trim();
    const role = document.getElementById('self-role').value;
    if (!name || !role) { alert('Please fill in your name and role level.'); return; }
  } else {
    const mgrName = document.getElementById('mgr-name').value.trim();
    const empSel = document.getElementById('mgr-employee-select').value;
    if (!mgrName || !empSel) { alert('Please enter your name and select an employee.'); return; }
    selectedSelfAssessmentId = parseInt(empSel, 10);
    const sa = selfAssessments.find(s => s.id === selectedSelfAssessmentId);
    document.getElementById('self-role').value = sa.role_level; // reuse for scoring
  }
  document.getElementById('step-identity').classList.add('hidden');
  document.getElementById('step-rubric').classList.remove('hidden');
  renderCompetencyCards();
}

function renderCompetencyCards() {
  const container = document.getElementById('competency-cards');
  container.innerHTML = '';
  RUBRICS.competencies.forEach(comp => {
    const card = document.createElement('div');
    card.className = 'competency-card';
    card.innerHTML = `
      <div class="competency-title">${comp.label}</div>
      <div class="competency-desc">${comp.description}</div>
      <div class="score-options" id="options-${comp.id}">
        ${RUBRICS.descriptors.map(d => `
          <div class="score-option" data-competency="${comp.id}" data-score="${d.score}" data-descriptor="${d.label}"
               onclick="selectScore('${comp.id}', ${d.score}, '${d.label}', this)">
            <div class="score-num">${d.score}</div>
            <div class="score-label">${d.label}</div>
          </div>
        `).join('')}
      </div>
    `;
    container.appendChild(card);
  });
}

function selectScore(competencyId, score, descriptor, el) {
  document.querySelectorAll(`[data-competency="${competencyId}"]`)
    .forEach(e => e.classList.remove('selected'));
  el.classList.add('selected');
  el.dataset.selected = 'true';
}

function buildScores() {
  const scores = {};
  for (const comp of RUBRICS.competencies) {
    const selected = document.querySelector(`[data-competency="${comp.id}"].selected`);
    if (!selected) return null;
    scores[comp.id] = {
      score: parseInt(selected.dataset.score, 10),
      descriptor: selected.dataset.descriptor
    };
  }
  return scores;
}

async function submitAssessment() {
  const errEl = document.getElementById('submit-error');
  errEl.textContent = '';

  const scores = buildScores();
  if (!scores) { errEl.textContent = 'Please rate all competencies before submitting.'; return; }

  let payload;
  if (currentMode === 'self') {
    const name = document.getElementById('self-name').value.trim();
    const role = document.getElementById('self-role').value;
    payload = { assessor_type: 'self', employee_name: name, assessor_name: name,
                role_level: role, scores };
  } else {
    const mgrName = document.getElementById('mgr-name').value.trim();
    const sa = selfAssessments.find(s => s.id === selectedSelfAssessmentId);
    payload = { assessor_type: 'manager', employee_name: sa.employee_name,
                assessor_name: mgrName, role_level: sa.role_level,
                self_assessment_id: selectedSelfAssessmentId, scores };
  }

  const res = await fetch('/api/assessments', {
    method: 'POST', headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });

  if (res.ok) {
    document.getElementById('step-rubric').classList.add('hidden');
    document.getElementById('success-screen').style.display = 'block';
  } else {
    const data = await res.json();
    errEl.textContent = data.error || 'Submission failed. Please try again.';
  }
}

loadRubrics();
```

- [ ] **Step 3: Start the app and manually test both flows**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -c "from app import init_db; init_db()"
python app.py
```

Open `http://localhost:5001` in a browser. Verify:
- Self-assessment mode: enter name, select role, rate 6 competencies, submit → success screen
- Manager mode: enter manager name, select employee from dropdown (requires a prior self-assessment), rate 6 competencies, submit → success screen
- Submitting a second manager assessment for the same employee shows the 409 error message

- [ ] **Step 4: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/templates/participant.html projects/groupon-competency/static/participant.js
git commit -m "feat: rewrite participant UI for competency assessment (self and manager modes)"
```

---

## Task 9: Admin frontend

**Files:**
- Modify: `projects/groupon-competency/templates/admin.html`
- Modify: `projects/groupon-competency/static/admin.js`

- [ ] **Step 1: Rewrite admin.html**

Overwrite `~/Desktop/CoS/projects/groupon-competency/templates/admin.html` with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Groupon Competency — Admin</title>
  <link rel="stylesheet" href="/static/admin-styles.css">
  <style>
    body { font-family: sans-serif; margin: 0; background: #f5f5f5; }
    #login-screen { max-width: 360px; margin: 6rem auto; background: white;
                    padding: 2rem; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
    #app { display: none; max-width: 1100px; margin: 0 auto; padding: 2rem; }
    nav { display: flex; gap: 1rem; margin-bottom: 2rem; }
    nav button { padding: 0.5rem 1.2rem; border: none; border-radius: 4px;
                 background: #ddd; cursor: pointer; }
    nav button.active { background: #1a73e8; color: white; }
    table { width: 100%; border-collapse: collapse; background: white; border-radius: 8px;
            overflow: hidden; }
    th { background: #1a73e8; color: white; padding: 0.7rem 1rem; text-align: left; }
    td { padding: 0.6rem 1rem; border-bottom: 1px solid #eee; }
    tr:last-child td { border-bottom: none; }
    .badge { padding: 0.2rem 0.6rem; border-radius: 12px; font-size: 0.8rem;
             background: #e8f0fe; color: #1a73e8; }
    .flagged { background: #fce8e6; color: #d93025; }
    .filter-bar { display: flex; gap: 1rem; margin-bottom: 1rem; }
    .filter-bar input, .filter-bar select { padding: 0.4rem 0.7rem; border: 1px solid #ddd;
                                             border-radius: 4px; }
    #gap-view { display: none; }
    .gap-summary { background: white; border-radius: 8px; padding: 1.5rem; margin-bottom: 1rem; }
    .export-btn { padding: 0.5rem 1rem; background: #1a73e8; color: white;
                  border: none; border-radius: 4px; cursor: pointer; margin-right: 0.5rem; }
    .delete-btn { color: #d93025; background: none; border: none; cursor: pointer; }
  </style>
</head>
<body>

<!-- Login -->
<div id="login-screen">
  <h2>Admin Login</h2>
  <input type="password" id="password" placeholder="Password" style="width:100%;padding:0.5rem;margin-bottom:1rem;">
  <button onclick="login()" style="width:100%;padding:0.6rem;background:#1a73e8;color:white;border:none;border-radius:4px;cursor:pointer;">
    Login
  </button>
  <div id="login-error" style="color:red;margin-top:0.5rem;"></div>
</div>

<!-- Dashboard -->
<div id="app">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem;">
    <h1 style="margin:0;">Groupon IT Competency — Admin</h1>
    <button onclick="logout()" style="background:none;border:1px solid #ddd;padding:0.4rem 0.8rem;border-radius:4px;cursor:pointer;">
      Logout
    </button>
  </div>

  <nav>
    <button class="active" id="nav-assessments" onclick="showView('assessments')">Assessments</button>
    <button id="nav-gap" onclick="showView('gap')">Gap Analysis</button>
  </nav>

  <!-- Assessments list view -->
  <div id="assessments-view">
    <div style="display:flex;justify-content:space-between;margin-bottom:1rem;align-items:center;">
      <div class="filter-bar">
        <input type="text" id="filter-name" placeholder="Filter by name" oninput="applyFilters()">
        <select id="filter-type" onchange="applyFilters()">
          <option value="">All types</option>
          <option value="self">Self</option>
          <option value="manager">Manager</option>
        </select>
        <select id="filter-role" onchange="applyFilters()">
          <option value="">All roles</option>
        </select>
      </div>
      <button class="export-btn" onclick="exportCSV()">Export CSV</button>
    </div>
    <table>
      <thead>
        <tr>
          <th>Employee</th><th>Role</th><th>Type</th><th>Assessor</th>
          <th>Score</th><th>Recommendation</th><th>Date</th><th></th>
        </tr>
      </thead>
      <tbody id="assessments-tbody"></tbody>
    </table>
  </div>

  <!-- Gap analysis view -->
  <div id="gap-view">
    <div style="margin-bottom:1rem;">
      <label>Select employee (self-assessment):
        <select id="gap-employee-select" onchange="loadGapAnalysis(this.value)"
                style="margin-left:0.5rem;padding:0.4rem;">
          <option value="">— Select —</option>
        </select>
      </label>
    </div>
    <div id="gap-content"></div>
  </div>
</div>

<script src="/static/admin.js"></script>
</body>
</html>
```

- [ ] **Step 2: Rewrite admin.js**

Overwrite `~/Desktop/CoS/projects/groupon-competency/static/admin.js` with:

```javascript
let RUBRICS = null;
let allAssessments = [];

async function loadRubrics() {
  const res = await fetch('/api/rubrics');
  RUBRICS = await res.json();
  const roleFilter = document.getElementById('filter-role');
  RUBRICS.role_levels.forEach(rl => {
    const opt = document.createElement('option');
    opt.value = rl.id; opt.textContent = rl.label;
    roleFilter.appendChild(opt);
  });
}

async function login() {
  const pw = document.getElementById('password').value;
  const res = await fetch('/api/auth/login', {
    method: 'POST', headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ password: pw })
  });
  if (res.ok) {
    document.getElementById('login-screen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    await loadRubrics();
    loadAssessments();
  } else {
    document.getElementById('login-error').textContent = 'Invalid password.';
  }
}

async function logout() {
  await fetch('/api/auth/logout', { method: 'POST' });
  location.reload();
}

async function loadAssessments() {
  const res = await fetch('/api/assessments');
  allAssessments = await res.json();
  applyFilters();
  populateGapDropdown();
}

function getLevelRecommendation(score) {
  for (const band of RUBRICS.score_bands) {
    if (score >= band.min && score <= band.max) return band.label;
  }
  return '';
}

function getRoleLabel(id) {
  const rl = RUBRICS.role_levels.find(r => r.id === id);
  return rl ? rl.label : id;
}

function applyFilters() {
  const nameFilter = document.getElementById('filter-name').value.toLowerCase();
  const typeFilter = document.getElementById('filter-type').value;
  const roleFilter = document.getElementById('filter-role').value;

  const filtered = allAssessments.filter(a =>
    (!nameFilter || a.employee_name.toLowerCase().includes(nameFilter)) &&
    (!typeFilter || a.assessor_type === typeFilter) &&
    (!roleFilter || a.role_level === roleFilter)
  );

  const tbody = document.getElementById('assessments-tbody');
  tbody.innerHTML = '';
  filtered.forEach(a => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${a.employee_name}</td>
      <td>${getRoleLabel(a.role_level)}</td>
      <td><span class="badge">${a.assessor_type}</span></td>
      <td>${a.assessor_name}</td>
      <td>${parseFloat(a.weighted_total).toFixed(2)}</td>
      <td>${getLevelRecommendation(a.weighted_total)}</td>
      <td>${a.submitted_at.slice(0, 10)}</td>
      <td><button class="delete-btn" onclick="deleteAssessment(${a.id})">Delete</button></td>
    `;
    tbody.appendChild(tr);
  });
}

async function deleteAssessment(id) {
  if (!confirm('Delete this assessment? This cannot be undone.')) return;
  await fetch(`/api/assessments/${id}`, { method: 'DELETE' });
  loadAssessments();
}

function populateGapDropdown() {
  const sel = document.getElementById('gap-employee-select');
  sel.innerHTML = '<option value="">— Select —</option>';
  allAssessments.filter(a => a.assessor_type === 'self').forEach(a => {
    const opt = document.createElement('option');
    opt.value = a.id;
    opt.textContent = `${a.employee_name} (${getRoleLabel(a.role_level)})`;
    sel.appendChild(opt);
  });
}

async function loadGapAnalysis(selfId) {
  const content = document.getElementById('gap-content');
  if (!selfId) { content.innerHTML = ''; return; }
  const res = await fetch(`/api/gap-analysis/${selfId}`);
  if (!res.ok) {
    const err = await res.json();
    content.innerHTML = `<p style="color:#d93025">${err.error}</p>`;
    return;
  }
  const data = await res.json();
  const { self_assessment: sa, manager_assessment: ma, gaps, narrative } = data;

  content.innerHTML = `
    <div class="gap-summary">
      <div style="display:flex;gap:2rem;margin-bottom:1rem;">
        <div>
          <strong>Self Assessment</strong><br>
          Score: ${sa.weighted_total.toFixed(2)}<br>
          ${sa.recommendation.label}: ${sa.recommendation.description}
        </div>
        ${ma ? `
        <div>
          <strong>Manager Assessment</strong><br>
          Assessed by: ${ma.assessor_name}<br>
          Score: ${ma.weighted_total.toFixed(2)}<br>
          ${ma.recommendation.label}: ${ma.recommendation.description}
        </div>` : '<div><em>No manager assessment yet.</em></div>'}
      </div>
      ${narrative ? `<p><strong>Summary:</strong> ${narrative}</p>` : ''}
    </div>
    <table>
      <thead>
        <tr><th>Competency</th><th>Self</th>${ma ? '<th>Manager</th><th>Gap</th>' : ''}</tr>
      </thead>
      <tbody>
        ${gaps.map(g => `
          <tr>
            <td>${g.competency_label}</td>
            <td>${g.self_score}</td>
            ${ma ? `
              <td>${g.manager_score}</td>
              <td class="${g.flagged ? 'flagged' : ''}">${g.difference > 0 ? '+' : ''}${g.difference}</td>
            ` : ''}
          </tr>
        `).join('')}
      </tbody>
    </table>
    <br>
    <button class="export-btn" onclick="exportPDF(${sa.id})">Export PDF</button>
  `;
}

async function exportPDF(selfId) {
  window.location.href = `/api/export/pdf/${selfId}`;
}

async function exportCSV() {
  window.location.href = '/api/export/csv';
}

function showView(view) {
  document.getElementById('assessments-view').style.display = view === 'assessments' ? 'block' : 'none';
  document.getElementById('gap-view').style.display = view === 'gap' ? 'block' : 'none';
  document.getElementById('nav-assessments').classList.toggle('active', view === 'assessments');
  document.getElementById('nav-gap').classList.toggle('active', view === 'gap');
}

// Check if already logged in
fetch('/api/auth/check').then(res => {
  if (res.ok) {
    document.getElementById('login-screen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    loadRubrics().then(loadAssessments);
  }
});
```

- [ ] **Step 3: Manually test admin dashboard**

With the app running (`python app.py`), open `http://localhost:5001/admin`. Verify:
- Login with `admin123` works
- Assessment list shows submitted assessments with correct scores and recommendations
- Filters (name, type, role) work
- Delete removes an assessment from the list
- Gap Analysis tab: select an employee → side-by-side table appears, flagged gaps shown in red, narrative displays
- Export PDF downloads a PDF
- Export CSV downloads a CSV

- [ ] **Step 4: Commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/templates/admin.html projects/groupon-competency/static/admin.js
git commit -m "feat: rewrite admin dashboard with assessment list, gap analysis, and exports"
```

---

## Task 10: Final verification

- [ ] **Step 1: Run full test suite**

```bash
cd ~/Desktop/CoS/projects/groupon-competency
python -m pytest tests/ -v
```

Expected: all tests pass, no failures.

- [ ] **Step 2: End-to-end smoke test against all success criteria**

With the app running:

1. **SC1** — Complete a self-assessment as "Alice Smith" (engineer). Should submit in under 5 minutes.
2. **SC2** — Complete a manager assessment as "Bob Manager" for Alice. Should appear in admin list.
3. **SC3** — In admin, open Gap Analysis for Alice. Side-by-side table should show both assessments.
4. **SC4** — Verify weighted scores and recommendation badges are correct for the role level (spot-check one manually using the weights from `rubrics.json`).
5. **SC5** — Export PDF for Alice and CSV for all. Verify both download and contain correct data.

- [ ] **Step 3: Final commit**

```bash
cd ~/Desktop/CoS
git add projects/groupon-competency/
git commit -m "feat: complete groupon-competency implementation — all success criteria verified"
```
