import { useState } from "react";
import { Button } from "@/components/ui/button";
import FeatureCard from "@/components/FeatureCard";
import ProblemAnalyzer from "@/components/ProblemAnalyzer";
import ResultsDisplay from "@/components/ResultsDisplay";
import { Brain, Target, Building2, Sparkles, Globe, RotateCcw } from "lucide-react";
import { useToast } from "@/hooks/use-toast";

interface SDGMatch {
  id: number;
  name: string;
  relevance: number;
  description: string;
}

interface Solution {
  type: "individual" | "organizational" | "government";
  title: string;
  description: string;
  steps: string[];
  impact: string;
  timeframe: string;
}

const Index: React.FC = () => {
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [showResults, setShowResults] = useState(false);
  const [analysisData, setAnalysisData] = useState<{
    problem: string;
    country: string;
    sdgMatches: SDGMatch[];
    solutions: Solution[];
  } | null>(null);
  
  const { toast } = useToast();

  const analyzeProblems = async (problem: string, country: string) => {
    setIsAnalyzing(true);
    await new Promise(resolve => setTimeout(resolve, 3000));

    const problemLower = problem.toLowerCase();
    const sdgMatches: SDGMatch[] = [];
    const solutions: Solution[] = [];

    // SDG Matching
    if (problemLower.includes('traffic') || problemLower.includes('transport') || problemLower.includes('pollution')) {
      sdgMatches.push(
        { id: 11, name: "Sustainable Cities and Communities", relevance: 95, description: "Make cities and human settlements inclusive, safe, resilient and sustainable" },
        { id: 3, name: "Good Health and Well-being", relevance: 78, description: "Ensure healthy lives and promote well-being for all at all ages" },
        { id: 13, name: "Climate Action", relevance: 85, description: "Take urgent action to combat climate change and its impacts" }
      );
    }
    if (problemLower.includes('education') || problemLower.includes('school') || problemLower.includes('learning')) {
      sdgMatches.push({ id: 4, name: "Quality Education", relevance: 95, description: "Ensure inclusive and equitable quality education and promote lifelong learning opportunities for all" });
    }
    if (problemLower.includes('poverty') || problemLower.includes('income') || problemLower.includes('economic')) {
      sdgMatches.push(
        { id: 1, name: "No Poverty", relevance: 90, description: "End poverty in all its forms everywhere" },
        { id: 8, name: "Decent Work and Economic Growth", relevance: 82, description: "Promote sustained, inclusive and sustainable economic growth, full and productive employment and decent work for all" }
      );
    }
    if (problemLower.includes('water') || problemLower.includes('sanitation')) {
      sdgMatches.push({ id: 6, name: "Clean Water and Sanitation", relevance: 92, description: "Ensure availability and sustainable management of water and sanitation for all" });
    }
    if (sdgMatches.length === 0) {
      sdgMatches.push(
        { id: 11, name: "Sustainable Cities and Communities", relevance: 85, description: "Make cities and human settlements inclusive, safe, resilient and sustainable" },
        { id: 17, name: "Partnerships for the Goals", relevance: 70, description: "Strengthen the means of implementation and revitalize the global partnership for sustainable development" }
      );
    }

    // Solutions
    if (problemLower.includes('traffic') || problemLower.includes('transport')) {
      solutions.push(
        {
          type: "individual",
          title: "Personal Mobility Transformation",
          description: "Adopt sustainable transportation habits and influence your immediate community to reduce traffic congestion and emissions.",
          steps: [
            "Switch to public transport, cycling, or walking for daily commutes",
            "Organize carpooling groups with neighbors and colleagues",
            "Use ride-sharing apps for occasional trips instead of private vehicles",
            "Advocate for bike lanes and pedestrian infrastructure in your area",
            "Track and share your carbon footprint reduction with others"
          ],
          impact: "Reduce personal transport emissions by 60-80% and inspire 10-15 others to adopt similar practices",
          timeframe: "3-6 months for habit formation"
        },
        {
          type: "organizational",
          title: "Corporate Mobility Management Program",
          description: "Implement comprehensive workplace transportation solutions that reduce employee car dependency and promote sustainable commuting.",
          steps: [
            "Conduct employee commute surveys and transportation needs assessment",
            "Negotiate corporate discounts with public transport providers",
            "Implement flexible working hours to reduce peak-time congestion",
            "Provide secure bike storage and shower facilities for cyclists",
            "Launch internal campaigns promoting sustainable transport options",
            "Measure and report transportation-related emissions reductions"
          ],
          impact: "Reduce organizational transport footprint by 40-60% and improve employee satisfaction scores by 25%",
          timeframe: "6-12 months for full implementation"
        },
        {
          type: "government",
          title: "Integrated Sustainable Urban Mobility Plan",
          description: "Develop and implement a comprehensive transportation strategy that prioritizes public transport, active mobility, and smart traffic management.",
          steps: [
            "Conduct city-wide mobility assessment and stakeholder consultations",
            "Invest in Bus Rapid Transit (BRT) or light rail infrastructure",
            "Implement dynamic traffic management systems with real-time optimization",
            "Create extensive cycling and pedestrian networks with proper safety measures",
            "Introduce congestion pricing in high-traffic areas",
            "Establish park-and-ride facilities at transit hubs",
            "Launch public awareness campaigns about sustainable mobility options"
          ],
          impact: "Reduce city-wide traffic congestion by 35-50%, cut transport emissions by 40%, and improve air quality index by 30%",
          timeframe: "2-5 years for comprehensive implementation"
        }
      );
    } else {
      solutions.push(
        {
          type: "individual",
          title: "Community Action Initiative",
          description: "Start grassroots efforts to address the problem at the local level through community engagement and awareness building.",
          steps: [
            "Research successful solutions implemented in similar contexts",
            "Connect with local community groups and organizations",
            "Organize awareness events and educational workshops",
            "Create social media campaigns to raise visibility",
            "Collaborate with local authorities and stakeholders"
          ],
          impact: "Build awareness among 100-500 community members and inspire local action",
          timeframe: "2-4 months for initial impact"
        },
        {
          type: "organizational",
          title: "Strategic Partnership Program",
          description: "Develop organizational capacity and partnerships to address the challenge through systematic approaches and resource mobilization.",
          steps: [
            "Conduct comprehensive stakeholder analysis",
            "Develop partnerships with relevant organizations and institutions",
            "Create pilot programs to test solutions",
            "Implement monitoring and evaluation systems",
            "Scale successful interventions across broader networks"
          ],
          impact: "Create sustainable organizational solutions affecting 1,000-10,000 beneficiaries",
          timeframe: "6-18 months for significant impact"
        },
        {
          type: "government",
          title: "Policy and Infrastructure Development",
          description: "Implement policy reforms and infrastructure investments to address the challenge at the systemic level with long-term sustainability.",
          steps: [
            "Commission research studies and feasibility assessments",
            "Engage in multi-stakeholder consultations and policy dialogue",
            "Draft and enact relevant legislation or policy frameworks",
            "Allocate budget and resources for implementation",
            "Establish monitoring systems and performance indicators",
            "Create accountability mechanisms and regular review processes"
          ],
          impact: "Address systemic issues affecting 10,000-1,000,000+ people with policy-level changes",
          timeframe: "1-3 years for policy implementation and early results"
        }
      );
    }

    setAnalysisData({ problem, country, sdgMatches, solutions });
    setIsAnalyzing(false);
    setShowResults(true);

    toast({
      title: "Analysis Complete!",
      description: `Found ${sdgMatches.length} relevant SDGs and ${solutions.length} comprehensive solutions.`,
    });
  };

  const resetAnalysis = () => {
    setShowResults(false);
    setAnalysisData(null);
  };

  return (
    <div className="min-h-screen w-full bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900">
      <div className="container mx-auto px-4 py-8">
        {!showResults ? (
          <>
            <div className="text-center mb-12 animate-fade-in">
              <div className="flex justify-center mb-8">
                <img 
                  src="/lovable-uploads/fadffd3a-d655-4e4c-bc8f-c572791a8275.png" 
                  alt="VIDA CORE Logo"
                  className="h-24 w-auto opacity-90 hover:opacity-100 transition-opacity duration-300"
                />
              </div>
              <div className="flex justify-center mb-6">
                <div className="p-4 rounded-full gradient-primary animate-glow-pulse">
                  <Globe className="h-12 w-12 text-white" />
                </div>
              </div>
              <h1 className="text-5xl md:text-6xl font-bold text-foreground mb-6 leading-tight">
                SDG Impact{" "}
                <span className="bg-gradient-to-r from-purple-400 via-pink-400 to-cyan-400 bg-clip-text text-transparent">
                  Simulator
                </span>
              </h1>
              <p className="text-xl text-muted-foreground max-w-3xl mx-auto mb-8 leading-relaxed">
                Transform your local challenges into global solutions with AI-powered insights, 
                comprehensive SDG mapping, and actionable strategies for lasting impact.
              </p>
              <div className="flex justify-center space-x-2 text-sm text-muted-foreground">
                <Sparkles className="h-4 w-4 animate-float" />
                <span>Powered by advanced AI analysis</span>
                <Sparkles className="h-4 w-4 animate-float" />
              </div>
            </div>
            <div className="grid md:grid-cols-3 gap-6 mb-12">
              <FeatureCard
                icon={Brain}
                title="Smart Analysis"
                description="Advanced AI algorithms analyze your problem context, identifying relevant SDGs with precision matching and impact assessment."
                gradient="gradient-feature"
              />
              <FeatureCard
                icon={Target}
                title="Actionable Solutions"
                description="Get specific, measurable action plans tailored for individual, organizational, and government-level implementation."
                gradient="gradient-feature"
              />
              <FeatureCard
                icon={Building2}
                title="Government Initiatives"
                description="Access country-specific programs, policies, and resources that align with your problem and SDG targets."
                gradient="gradient-feature"
              />
            </div>
            <div className="max-w-4xl mx-auto">
              <ProblemAnalyzer onAnalyze={analyzeProblems} isAnalyzing={isAnalyzing} />
            </div>
          </>
        ) : (
          <>
            <div className="flex items-center justify-between mb-8">
              <div>
                <h1 className="text-3xl font-bold text-foreground mb-2">Analysis Results</h1>
                <p className="text-muted-foreground">Comprehensive SDG mapping and solution strategies</p>
              </div>
              <Button onClick={resetAnalysis} variant="glass" size="lg">
                <RotateCcw className="h-4 w-4 mr-2" />
                New Analysis
              </Button>
            </div>
            {analysisData && (
              <ResultsDisplay
                problem={analysisData.problem}
                country={analysisData.country}
                sdgMatches={analysisData.sdgMatches}
                solutions={analysisData.solutions}
              />
            )}
          </>
        )}
      </div>
    </div>
  );
};

export default Index;
