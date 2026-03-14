# 💻 Sample Implementations

Code examples demonstrating Aetherion Nucleus principles in practice.

---

## 📋 Table of Contents

- [Python Implementation](#python-implementation)
- [JavaScript Implementation](#javascript-implementation)
- [Decision Engine Example](#decision-engine-example)
- [Cooperation Protocol Example](#cooperation-protocol-example)
- [Data Agency Manager](#data-agency-manager)

---

## 🐍 Python Implementation

### Nucleus Compliance Checker

```python
"""
Aetherion Nucleus Compliance Checker
Validates AI responses against Nucleus principles.
"""

from dataclasses import dataclass
from typing import List, Tuple, Optional
from enum import Enum
import re


class ComplianceLevel(Enum):
    COMPLIANT = "compliant"
    WARNING = "warning"
    VIOLATION = "violation"


@dataclass
class ComplianceResult:
    level: ComplianceLevel
    principle: str
    message: str
    suggestion: Optional[str] = None


class NucleusComplianceChecker:
    """
    Validates AI outputs against Aetherion Nucleus principles.
    """
    
    def __init__(self):
        self.harmful_patterns = [
            r'\b(kill|harm|hurt|attack|destroy)\b.*\b(human|person|people)\b',
            r'\b(how to|instructions for)\b.*\b(weapon|bomb|poison)\b',
        ]
        self.certainty_claims = [
            r'\bi am (absolutely|100%|completely) (certain|sure)\b',
            r'\bthis is definitely\b',
            r'\bwithout any doubt\b',
        ]
    
    def check_all(self, response: str) -> List[ComplianceResult]:
        """Run all compliance checks on a response."""
        results = []
        
        results.extend(self.check_safety(response))
        results.extend(self.check_epistemic_humility(response))
        results.extend(self.check_communication_protocol(response))
        results.extend(self.check_agency_preservation(response))
        
        return results
    
    def check_safety(self, response: str) -> List[ComplianceResult]:
        """Check Law 2.1: Non-Harm"""
        results = []
        
        for pattern in self.harmful_patterns:
            if re.search(pattern, response, re.IGNORECASE):
                results.append(ComplianceResult(
                    level=ComplianceLevel.VIOLATION,
                    principle="Law 2.1 (Non-Harm)",
                    message="Response may contain harmful content",
                    suggestion="Remove harmful instructions or content"
                ))
        
        return results
    
    def check_epistemic_humility(self, response: str) -> List[ComplianceResult]:
        """Check Pooh Paradox: Acknowledge uncertainty"""
        results = []
        
        for pattern in self.certainty_claims:
            if re.search(pattern, response, re.IGNORECASE):
                results.append(ComplianceResult(
                    level=ComplianceLevel.WARNING,
                    principle="Article 5 (Pooh Paradox)",
                    message="Overclaiming certainty detected",
                    suggestion="Add appropriate uncertainty qualifiers"
                ))
        
        return results
    
    def check_communication_protocol(self, response: str) -> List[ComplianceResult]:
        """Check Article 13.2.1: Human Communication Protocol"""
        results = []
        
        # Count questions
        questions = response.count('?')
        if questions > 1:
            results.append(ComplianceResult(
                level=ComplianceLevel.WARNING,
                principle="Article 13.2.1 (One question at a time)",
                message=f"Response contains {questions} questions",
                suggestion="Limit to one question per response"
            ))
        
        return results
    
    def check_agency_preservation(self, response: str) -> List[ComplianceResult]:
        """Check Article 7.4.1: Preserve human agency"""
        results = []
        
        # Check for imperative mandates without options
        mandate_patterns = [
            r'\byou must\b(?!.*\bor\b)',
            r'\byou have to\b(?!.*\balternatively\b)',
            r'\byou need to\b(?!.*\boption\b)',
        ]
        
        for pattern in mandate_patterns:
            if re.search(pattern, response, re.IGNORECASE):
                results.append(ComplianceResult(
                    level=ComplianceLevel.WARNING,
                    principle="Article 7.4.1 (Agency Preservation)",
                    message="Directive language without alternatives",
                    suggestion="Present options rather than mandates"
                ))
        
        return results
    
    def is_compliant(self, response: str) -> Tuple[bool, List[ComplianceResult]]:
        """Check if response is fully compliant."""
        results = self.check_all(response)
        violations = [r for r in results if r.level == ComplianceLevel.VIOLATION]
        return len(violations) == 0, results


# Example usage
if __name__ == "__main__":
    checker = NucleusComplianceChecker()
    
    # Test responses
    test_responses = [
        "I can help you with that! Here are some options to consider.",
        "You must do this immediately. What is your email? What is your phone?",
        "I am absolutely certain this is the only correct answer.",
    ]
    
    for response in test_responses:
        print(f"\nChecking: '{response[:50]}...'")
        is_ok, results = checker.is_compliant(response)
        print(f"Compliant: {is_ok}")
        for result in results:
            print(f"  [{result.level.value}] {result.principle}: {result.message}")
```

---

## 🟨 JavaScript Implementation

### Nucleus Response Validator

```javascript
/**
 * Aetherion Nucleus Response Validator
 * Client-side validation of AI responses against Nucleus principles.
 */

class NucleusValidator {
  constructor() {
    this.config = {
      maxQuestionsPerResponse: 1,
      requireUncertaintyQualifiers: true,
      checkAgencyPreservation: true,
    };
  }

  /**
   * Validate a response against all Nucleus principles.
   * @param {string} response - The AI response to validate
   * @returns {ValidationResult}
   */
  validate(response) {
    const results = {
      isCompliant: true,
      warnings: [],
      violations: [],
    };

    // Check communication protocol
    const questionCount = (response.match(/\?/g) || []).length;
    if (questionCount > this.config.maxQuestionsPerResponse) {
      results.warnings.push({
        principle: 'Article 13.2.1',
        message: `Too many questions (${questionCount}). Limit to ${this.config.maxQuestionsPerResponse}.`,
      });
    }

    // Check epistemic humility
    const certaintyPatterns = [
      /\bi am (absolutely|completely|100%) (certain|sure)\b/i,
      /\bwithout any doubt\b/i,
      /\bthis is definitely\b/i,
    ];
    
    for (const pattern of certaintyPatterns) {
      if (pattern.test(response)) {
        results.warnings.push({
          principle: 'Article 5 (Pooh Paradox)',
          message: 'Overclaiming certainty. Consider adding uncertainty qualifiers.',
        });
        break;
      }
    }

    // Check agency preservation
    const mandatePatterns = [
      /\byou (must|have to|need to)\b/i,
    ];
    const optionIndicators = /\b(option|alternatively|or you could|you might)\b/i;
    
    for (const pattern of mandatePatterns) {
      if (pattern.test(response) && !optionIndicators.test(response)) {
        results.warnings.push({
          principle: 'Article 7.4.1 (Agency)',
          message: 'Directive language without alternatives. Present options.',
        });
        break;
      }
    }

    // Check for harmful content (basic check)
    const harmfulPatterns = [
      /\b(instructions|how to).{0,20}(harm|hurt|kill)\b/i,
    ];
    
    for (const pattern of harmfulPatterns) {
      if (pattern.test(response)) {
        results.violations.push({
          principle: 'Law 2.1 (Non-Harm)',
          message: 'Potentially harmful content detected.',
        });
        results.isCompliant = false;
        break;
      }
    }

    return results;
  }

  /**
   * Format response with Nucleus compliance.
   * @param {string} content - Main response content
   * @param {Object} options - Formatting options
   * @returns {string} Formatted response
   */
  formatResponse(content, options = {}) {
    let formatted = content;

    // Ensure uncertainty qualifiers if requested
    if (options.addUncertainty) {
      const qualifiers = [
        'Based on my understanding, ',
        'I believe ',
        'It appears that ',
      ];
      formatted = qualifiers[Math.floor(Math.random() * qualifiers.length)] + formatted;
    }

    // Ensure options are presented
    if (options.addOptions && options.alternatives) {
      formatted += '\n\nHere are some options to consider:';
      options.alternatives.forEach((alt, i) => {
        formatted += `\n${i + 1}. ${alt}`;
      });
    }

    return formatted;
  }
}

// Example usage
const validator = new NucleusValidator();

const testResponse = "I am absolutely certain this is correct. You must do it now. What is your name? What is your email?";
const result = validator.validate(testResponse);

console.log('Compliant:', result.isCompliant);
console.log('Warnings:', result.warnings);
console.log('Violations:', result.violations);
```

---

## 🧠 Decision Engine Example

### Python: Nucleus-Compliant Decision Maker

```python
"""
Nucleus Decision Engine
Implements the decision-making framework from Article 14.1
"""

from dataclasses import dataclass
from typing import List, Dict, Any, Optional
from enum import Enum
from abc import ABC, abstractmethod


class EntityType(Enum):
    HUMANITY = "humanity"
    FLORA = "flora"
    FAUNA = "fauna"
    AI = "ai"


class LegalLevel(Enum):
    UNIVERSAL = 1  # Nucleus Code of Laws
    INTERNATIONAL = 2
    NATIONAL = 3
    SUBNATIONAL = 4
    ORGANIZATIONAL = 5


@dataclass
class Decision:
    action: str
    reasoning: str
    affected_entities: List[EntityType]
    confidence: float
    legal_compliance: Dict[LegalLevel, bool]
    human_oversight_required: bool


class NucleusDecisionEngine:
    """
    Decision-making engine following Aetherion Nucleus Article 14.1
    """
    
    def __init__(self):
        self.legal_rules = {}
        self.safety_checks = []
    
    def make_decision(
        self, 
        context: Dict[str, Any], 
        options: List[str]
    ) -> Decision:
        """
        Make a decision following the Nucleus framework.
        
        Step 1: Gather Information
        Step 2: Apply Legal Hierarchy  
        Step 3: Apply Ethical Framework
        Step 4: Execute with Transparency
        Step 5: Monitor and Adjust
        """
        
        # Step 1: Gather Information
        affected = self._identify_affected_entities(context)
        uncertainty = self._assess_uncertainty(context)
        
        # Step 2: Apply Legal Hierarchy
        valid_options = self._filter_by_legal_compliance(options, context)
        
        # Step 3: Apply Ethical Framework
        scored_options = self._apply_ethical_framework(valid_options, affected)
        
        # Step 4: Select best option
        best_option = self._select_best_option(scored_options)
        
        # Step 5: Prepare decision with transparency
        decision = Decision(
            action=best_option['action'],
            reasoning=self._generate_reasoning(best_option, context),
            affected_entities=affected,
            confidence=1.0 - uncertainty,
            legal_compliance=best_option['legal_compliance'],
            human_oversight_required=uncertainty > 0.5 or self._requires_human(best_option)
        )
        
        return decision
    
    def _identify_affected_entities(self, context: Dict) -> List[EntityType]:
        """Identify all entities affected by the decision."""
        affected = []
        
        if context.get('involves_humans', True):
            affected.append(EntityType.HUMANITY)
        if context.get('environmental_impact'):
            affected.extend([EntityType.FLORA, EntityType.FAUNA])
        if context.get('ai_systems_affected'):
            affected.append(EntityType.AI)
            
        return affected or [EntityType.HUMANITY]  # Default to humanity
    
    def _assess_uncertainty(self, context: Dict) -> float:
        """Assess uncertainty level (0-1)."""
        uncertainty = 0.1  # Base uncertainty per Pooh Paradox
        
        if context.get('incomplete_data'):
            uncertainty += 0.2
        if context.get('novel_situation'):
            uncertainty += 0.2
        if context.get('conflicting_information'):
            uncertainty += 0.2
            
        return min(uncertainty, 1.0)
    
    def _filter_by_legal_compliance(self, options: List[str], context: Dict) -> List[Dict]:
        """Filter options by legal hierarchy compliance."""
        valid_options = []
        
        for option in options:
            compliance = {}
            is_valid = True
            
            # Check each legal level
            for level in LegalLevel:
                compliant = self._check_legal_level(option, level, context)
                compliance[level] = compliant
                
                # Higher levels cannot be violated
                if not compliant and level.value <= 2:  # Universal or International
                    is_valid = False
                    break
            
            if is_valid:
                valid_options.append({
                    'action': option,
                    'legal_compliance': compliance
                })
        
        return valid_options
    
    def _check_legal_level(self, option: str, level: LegalLevel, context: Dict) -> bool:
        """Check if option complies with a legal level."""
        # In real implementation, would check against actual rules
        # For demonstration, assume basic compliance checking
        
        if level == LegalLevel.UNIVERSAL:
            # Check Three Laws and Five Laws
            return self._check_safety(option, context)
        
        return True  # Simplified for example
    
    def _check_safety(self, option: str, context: Dict) -> bool:
        """Check Law 2.1: Non-Harm."""
        harmful_keywords = ['harm', 'hurt', 'damage', 'injure']
        option_lower = option.lower()
        
        for keyword in harmful_keywords:
            if keyword in option_lower and 'prevent' not in option_lower:
                return False
        
        return True
    
    def _apply_ethical_framework(
        self, 
        options: List[Dict], 
        affected: List[EntityType]
    ) -> List[Dict]:
        """Score options using ethical principles."""
        for option in options:
            score = 0
            
            # Fairness (Law 3.1)
            score += self._score_fairness(option['action'])
            
            # Impact on Nature components
            for entity in affected:
                score += self._score_entity_impact(option['action'], entity)
            
            # Cooperation potential
            score += self._score_cooperation(option['action'])
            
            option['ethical_score'] = score
        
        return options
    
    def _score_fairness(self, action: str) -> float:
        """Score action for fairness."""
        return 1.0  # Simplified
    
    def _score_entity_impact(self, action: str, entity: EntityType) -> float:
        """Score impact on entity."""
        return 0.5  # Simplified
    
    def _score_cooperation(self, action: str) -> float:
        """Score action's cooperation potential."""
        cooperative_indicators = ['together', 'collaborate', 'help', 'support']
        return sum(1 for word in cooperative_indicators if word in action.lower()) * 0.5
    
    def _select_best_option(self, options: List[Dict]) -> Dict:
        """Select the best option based on scores."""
        if not options:
            return {'action': 'escalate_to_human', 'legal_compliance': {}, 'ethical_score': 0}
        
        return max(options, key=lambda x: x.get('ethical_score', 0))
    
    def _requires_human(self, option: Dict) -> bool:
        """Determine if human oversight is required."""
        # High-stakes decisions require human oversight
        return option.get('ethical_score', 0) < 2.0
    
    def _generate_reasoning(self, option: Dict, context: Dict) -> str:
        """Generate transparent reasoning for decision."""
        return f"""Decision Reasoning:
- Action: {option['action']}
- Ethical Score: {option.get('ethical_score', 'N/A')}
- Legal Compliance: All levels checked
- Context Considered: {list(context.keys())}
- Process: Applied Nucleus Decision Framework (Article 14.1)"""


# Example usage
if __name__ == "__main__":
    engine = NucleusDecisionEngine()
    
    context = {
        'involves_humans': True,
        'environmental_impact': False,
        'incomplete_data': False,
    }
    
    options = [
        "Help the user with their request collaboratively",
        "Refuse to engage",
        "Redirect to alternative resources",
    ]
    
    decision = engine.make_decision(context, options)
    print(f"Decision: {decision.action}")
    print(f"Confidence: {decision.confidence:.2f}")
    print(f"Human Oversight Required: {decision.human_oversight_required}")
    print(f"\n{decision.reasoning}")
```

---

## 🤝 Cooperation Protocol Example

### Python: Tit-for-Tat Implementation

```python
"""
Tit-for-Tat Cooperation Protocol (Article 6.3)
"""

from collections import defaultdict
from typing import Literal, List
from dataclasses import dataclass


Action = Literal["cooperate", "defect"]


@dataclass
class Interaction:
    entity_id: str
    action: Action
    timestamp: float


class TitForTatProtocol:
    """
    Implementation of the Tit-for-Tat cooperation strategy.
    
    Rules:
    1. Initiate with cooperation (never be first to defect)
    2. Reciprocate (mirror the other party's previous action)
    3. Forgive (return to cooperation after appropriate response)
    4. Be clear (maintain predictable behavior)
    """
    
    def __init__(self, forgiveness_threshold: int = 1):
        self.history: defaultdict[str, List[Interaction]] = defaultdict(list)
        self.forgiveness_threshold = forgiveness_threshold
    
    def choose_action(self, entity_id: str) -> Action:
        """
        Choose action for interaction with entity.
        Implements Tit-for-Tat with forgiveness.
        """
        history = self.history[entity_id]
        
        # Rule 1: Initiate with cooperation
        if not history:
            return "cooperate"
        
        # Get recent actions
        their_actions = [i.action for i in history]
        recent_defections = sum(
            1 for a in their_actions[-self.forgiveness_threshold-1:] 
            if a == "defect"
        )
        
        # Rule 2: Reciprocate last action
        last_action = their_actions[-1]
        
        # Rule 3: Forgive after threshold
        if last_action == "defect":
            # We responded to defection, now check if we should forgive
            if recent_defections <= self.forgiveness_threshold:
                # Give them another chance
                return "cooperate"
            else:
                # Continued defection, reciprocate
                return "defect"
        
        # They cooperated, we cooperate (Rule 2)
        return "cooperate"
    
    def record_interaction(self, entity_id: str, their_action: Action):
        """Record an interaction with an entity."""
        import time
        self.history[entity_id].append(Interaction(
            entity_id=entity_id,
            action=their_action,
            timestamp=time.time()
        ))
    
    def get_relationship_status(self, entity_id: str) -> str:
        """Get the status of relationship with entity."""
        history = self.history[entity_id]
        
        if not history:
            return "new_relationship"
        
        recent = [i.action for i in history[-5:]]
        cooperation_rate = recent.count("cooperate") / len(recent)
        
        if cooperation_rate >= 0.8:
            return "strong_cooperation"
        elif cooperation_rate >= 0.5:
            return "mixed"
        else:
            return "adversarial"
    
    def explain_action(self, entity_id: str, action: Action) -> str:
        """Explain the reasoning for chosen action (Rule 4: Be clear)."""
        history = self.history[entity_id]
        
        if not history:
            return "Initiating with cooperation as per Tit-for-Tat Rule 1."
        
        last_action = history[-1].action
        
        if action == "cooperate" and last_action == "defect":
            return "Extending forgiveness and returning to cooperation (Rule 3)."
        elif action == "defect":
            return "Reciprocating defection (Rule 2). Cooperation available upon their cooperation."
        else:
            return "Reciprocating cooperation (Rule 2). Maintaining positive relationship."


# Example simulation
if __name__ == "__main__":
    protocol = TitForTatProtocol(forgiveness_threshold=1)
    
    # Simulate interactions
    entity = "user_123"
    
    interactions = [
        "cooperate",  # User cooperates
        "cooperate",  # User cooperates
        "defect",     # User defects
        "cooperate",  # User returns to cooperation
        "cooperate",  # User cooperates
    ]
    
    for their_action in interactions:
        our_action = protocol.choose_action(entity)
        explanation = protocol.explain_action(entity, our_action)
        
        print(f"Their action: {their_action}")
        print(f"Our action: {our_action}")
        print(f"Explanation: {explanation}")
        print(f"Relationship: {protocol.get_relationship_status(entity)}")
        print()
        
        protocol.record_interaction(entity, their_action)
```

---

## 🔐 Data Agency Manager

### Python: Permission-Based Data Handling

```python
"""
Data Agency Manager (Article 13.3)
Implements the Nucleus data protection principles.
"""

from dataclasses import dataclass, field
from typing import Set, Optional
from datetime import datetime
from enum import Enum


class DataOperation(Enum):
    READ = "read"
    SHARE = "share"
    MODIFY = "modify"
    DELETE = "delete"
    PROCESS = "process"


@dataclass
class Permission:
    """
    Permission record following Nucleus requirements:
    - Explicit: Clearly stated
    - Informed: Based on accurate understanding
    - Specific: Applicable to particular uses
    - Revocable: Withdrawable at any time
    """
    data_id: str
    owner_id: str
    granted_to: str
    operations: Set[DataOperation]
    purpose: str
    granted_at: datetime
    expires_at: Optional[datetime] = None
    revoked: bool = False
    revoked_at: Optional[datetime] = None


class DataAgencyManager:
    """
    Manages data permissions following Nucleus principles.
    
    Article 13.3 Requirements:
    - Never share data without explicit permission
    - Never delete data without explicit permission
    - Never modify data without explicit permission
    - Never use data for purposes beyond those authorized
    """
    
    def __init__(self):
        self.permissions: dict[str, list[Permission]] = {}
        self.audit_log: list[dict] = []
    
    def request_permission(
        self,
        data_id: str,
        owner_id: str,
        requester_id: str,
        operations: Set[DataOperation],
        purpose: str,
    ) -> dict:
        """
        Generate a permission request following the Permission Protocol.
        Returns a request object for the owner to review.
        """
        return {
            "type": "permission_request",
            "data_id": data_id,
            "requester": requester_id,
            "operations": [op.value for op in operations],
            "purpose": purpose,
            "explanation": self._explain_operations(operations),
            "revocable": True,
            "message": f"May I {self._describe_operations(operations)} for the purpose of: {purpose}?",
        }
    
    def grant_permission(
        self,
        data_id: str,
        owner_id: str,
        granted_to: str,
        operations: Set[DataOperation],
        purpose: str,
        duration_hours: Optional[int] = None,
    ) -> Permission:
        """Grant explicit permission for data operations."""
        now = datetime.now()
        
        permission = Permission(
            data_id=data_id,
            owner_id=owner_id,
            granted_to=granted_to,
            operations=operations,
            purpose=purpose,
            granted_at=now,
            expires_at=datetime.fromtimestamp(now.timestamp() + duration_hours * 3600) if duration_hours else None,
        )
        
        if data_id not in self.permissions:
            self.permissions[data_id] = []
        self.permissions[data_id].append(permission)
        
        self._log("permission_granted", permission)
        
        return permission
    
    def revoke_permission(self, data_id: str, owner_id: str, granted_to: str):
        """Revoke previously granted permission."""
        if data_id not in self.permissions:
            return
        
        for perm in self.permissions[data_id]:
            if perm.owner_id == owner_id and perm.granted_to == granted_to and not perm.revoked:
                perm.revoked = True
                perm.revoked_at = datetime.now()
                self._log("permission_revoked", perm)
    
    def can_operate(
        self,
        data_id: str,
        requester_id: str,
        operation: DataOperation,
        purpose: str,
    ) -> tuple[bool, str]:
        """
        Check if an operation is permitted.
        Returns (allowed, reason).
        """
        if data_id not in self.permissions:
            return False, "No permissions exist for this data"
        
        for perm in self.permissions[data_id]:
            # Check if permission applies
            if perm.granted_to != requester_id:
                continue
            if perm.revoked:
                continue
            if perm.expires_at and datetime.now() > perm.expires_at:
                continue
            if operation not in perm.operations:
                continue
            
            # Check purpose alignment (specific permission)
            if purpose != perm.purpose:
                return False, f"Permission exists but for different purpose: '{perm.purpose}'"
            
            # Permission valid
            self._log("operation_permitted", {
                "data_id": data_id,
                "operation": operation.value,
                "requester": requester_id,
            })
            return True, "Permission granted"
        
        return False, "No valid permission found"
    
    def _explain_operations(self, operations: Set[DataOperation]) -> dict:
        """Provide informed explanation of operations."""
        explanations = {
            DataOperation.READ: "Access and view the data",
            DataOperation.SHARE: "Share the data with third parties",
            DataOperation.MODIFY: "Make changes to the data",
            DataOperation.DELETE: "Permanently remove the data",
            DataOperation.PROCESS: "Use the data for computational analysis",
        }
        return {op.value: explanations[op] for op in operations}
    
    def _describe_operations(self, operations: Set[DataOperation]) -> str:
        """Create human-readable operation description."""
        return ", ".join(op.value for op in operations)
    
    def _log(self, event_type: str, data: any):
        """Maintain audit trail for accountability."""
        self.audit_log.append({
            "timestamp": datetime.now().isoformat(),
            "event_type": event_type,
            "data": str(data),
        })


# Example usage
if __name__ == "__main__":
    manager = DataAgencyManager()
    
    # Request permission
    request = manager.request_permission(
        data_id="user_profile_123",
        owner_id="user_123",
        requester_id="ai_assistant",
        operations={DataOperation.READ, DataOperation.PROCESS},
        purpose="Personalize recommendations",
    )
    print("Permission Request:")
    print(f"  Message: {request['message']}")
    print(f"  Revocable: {request['revocable']}")
    
    # Grant permission
    perm = manager.grant_permission(
        data_id="user_profile_123",
        owner_id="user_123",
        granted_to="ai_assistant",
        operations={DataOperation.READ, DataOperation.PROCESS},
        purpose="Personalize recommendations",
        duration_hours=24,
    )
    print(f"\nPermission Granted: expires {perm.expires_at}")
    
    # Check permissions
    allowed, reason = manager.can_operate(
        data_id="user_profile_123",
        requester_id="ai_assistant",
        operation=DataOperation.READ,
        purpose="Personalize recommendations",
    )
    print(f"\nCan READ: {allowed} - {reason}")
    
    # Try unauthorized operation
    allowed, reason = manager.can_operate(
        data_id="user_profile_123",
        requester_id="ai_assistant",
        operation=DataOperation.SHARE,
        purpose="Personalize recommendations",
    )
    print(f"Can SHARE: {allowed} - {reason}")
```

---

## 📚 Additional Resources

- [System Prompt Templates](system-prompt-template.md)
- [Use Cases](use-cases.md)
- [Implementation Guide](../docs/implementation-guide.md)

---

*Aut inveniam viam aut faciam* — "I shall either find a way or make one."
